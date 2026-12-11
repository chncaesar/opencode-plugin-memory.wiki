# Token & Prompt-Cache Governance Design

## 1. Purpose and Goals

Every turn in an AI coding session pays for the plugin's injected system prompt and tool descriptions. Regressions are easy to introduce silently: duplicating policy text in a tool description, inserting a volatile timestamp ahead of the static prefix, or expanding prompt copy can quietly inflate per-turn input tokens or invalidate provider-side prompt caching.

This design establishes a **lightweight, two-tier governance mechanism** to keep token usage and prompt-cache efficiency visible and protected over the lifetime of the project:

1. **Tier 1 — Automated Test Guardrails (primary defense, zero cost):** Runs automatically on every test run and in CI against a frozen fixture store. Catches prompt bloat, tool-description bloat, prefix-cache invalidation, and section-ordering regressions before code is merged.
2. **Tier 2 — Pre-Release Live Measurement (real-bill tracking, lightweight):** A single local command run manually before each release against an isolated OpenCode environment using the same frozen fixture store. Records actual input tokens and cache hit rates into a versioned history table committed to the repository.

### Non-Goals

- No cloud dashboard, external database, or CI-hosted LLM calls (CI holds no live provider credentials and should stay deterministic and free).
- No multi-trial statistical harness (running multiple back-to-back live trials against the same provider warms the server-side cache across trials and distorts cold-start measurements).
- No hard release blocker on live provider numbers (provider-side cache behavior can fluctuate transiently; Tier 2 warns and informs human judgment rather than failing a release).

---

## 2. Architecture Overview

```mermaid
flowchart LR
    Fixture["Frozen Fixture Store (15 global + 5 project memories)"]
    Fixture --> T1["Tier 1: Automated Test Guardrails (every test run / CI)"]
    Fixture --> T2["Tier 2: Pre-Release Live Check (1 manual run before release)"]
    T1 --> Gate["Pass / Fail Gate (size budgets, prefix stability, section order)"]
    T2 --> History["Visible History Table (version, host, model, tokens, cache %)"]
    History --> Warn["Compare vs. Previous Same-Host/Model Baseline (warn only)"]
```

Both tiers share the **exact same frozen fixture memory store** so that historical numbers remain strictly comparable across versions and are never distorted by the developer's personal memory store growing over time.

---

## 3. Shared Frozen Fixture Store

A dedicated, immutable fixture dataset lives in the repository and must never be edited casually:

- **Composition:** 15 realistic global active memories and 5 realistic project active memories (covering both English and Chinese titles, typical lengths and tags).
- **Invariance rule:** Any change to the fixture dataset resets the comparability of historical measurements and must be treated as a deliberate baseline reset in release notes and the history table.

---

## 4. Tier 1: Automated Test Guardrails

Tier 1 runs automatically as part of the standard unit test suite. It costs zero API credits, completes in milliseconds, and guards everything the plugin itself controls.

### 4.1 Checks Enforced

1. **Character Size Budgets (Hard Fail)**
   - Measure and bound four separate figures against the frozen fixture:
     - **Static system-prompt policy block** (intro + writing policy + examples)
     - **Global memory index block**
     - **Project memory index block**
     - **Combined tool descriptions** across all registered memory tools (explicitly catches policy duplication in tool schemas)
   - **Budget Calibration:** Establish initial ceilings from the current measured baseline plus a **5% headroom**.
   - **Change Workflow:** When an intentional change exceeds a ceiling, the test fails and prints the old ceiling vs. new measured size. Raising a ceiling is a single explicit constant update that stands out clearly in pull request review.

2. **Byte-Exact Prefix Stability (Hard Fail)**
   - Generate the system prompt across varying runtime conditions:
     - Different wall-clock timestamps (e.g., hours/days apart)
     - Different project workspace paths
     - Presence vs. absence of dynamic failure warnings (audit failure, publish failure, pending proposals)
   - Assert that the entire static prefix (intro + writing policy) is **byte-for-byte identical** across all variations, and that for the read-only integration, the prefix through the global memory index remains byte-for-byte identical across different project workspaces.

3. **Cache-Friendly Section Ordering (Hard Fail)**
   - Verify strict monotonic ordering from most static to most volatile:
     1. Fixed introduction and writing policy
     2. Global memory index
     3. Project memory index
     4. Per-workspace hints and dynamic notices/warnings (legacy notice, audit/publish warnings, pending-publish notices)
   - Verify that system-prompt warnings never embed volatile ISO timestamps (timestamps belong only in on-demand review output).

---

## 5. Tier 2: Pre-Release Live Measurement

Tier 2 measures real token billing and provider-side cache hits before a release, using the real OpenCode host CLI.

### 5.1 Isolated Execution Environment

To ensure token changes reflect only this plugin rather than unrelated user setup:

- Create a temporary isolated configuration directory containing **only** this plugin configured against the frozen fixture store.
- Do not load the developer's other OpenCode plugins, MCP servers, or personal global rules.
- Run OpenCode in **archived session mode** so benchmark runs never pollute the user's normal session list.

### 5.2 Conversation Protocol (1 Run, 3 Turns)

Execute a single 3-turn continuous conversation using minimal prompts that do not trigger tool calls:

- **Turn 1 (New archived session):** Minimal acknowledgement prompt (establishes the cold-start input token baseline and populates provider-side prefix cache).
- **Turn 2 (Continue same session):** Minimal arithmetic prompt (measures first cache-hit turn).
- **Turn 3 (Continue same session):** Minimal one-sentence conceptual prompt (confirms stable multi-turn cache hit rate).

Why **1 run** instead of 3 repeated runs:
- Keeps execution fast (~15 seconds) and inexpensive.
- Avoids cross-run cache contamination where Run 2's Turn 1 hits Run 1's warm server-side cache and skews cold-start readings.
- If a single run shows an anomalous cache drop due to transient provider behavior, the developer can manually re-run once to confirm.

### 5.3 Metrics Captured

For each pre-release run, capture:

- **Plugin version** (and short commit reference)
- **Date**
- **OpenCode CLI version**
- **Model identifier**
- **Fixture size** (e.g., `15G + 5P`)
- **Turn 1 total input tokens** (and percentage delta vs. previous comparable baseline)
- **Turn 2 cache hit rate** (`cached_read / total_input`, when reported by the host output)
- **Turn 3 cache hit rate** (`cached_read / total_input`, when reported by the host output)
- **Notes** (e.g., key optimization or baseline reset reason)

> **Capability Fallback:** Before finalizing the parser, verify whether the local OpenCode CLI JSON output includes cache-read token counts for the target provider. If a host version or provider omits cache-read fields, record Turn 1 total input tokens and leave cache-hit columns marked unavailable (`N/A`) rather than fabricating values.

### 5.4 Baseline Comparison and Warning Rules (Warn-Only)

Compare the current run against the **most recent historical row with the same OpenCode version and the same model**:

- **Same OpenCode version & same model:**
  - Flag a warning if **Turn 1 input tokens increase by more than 10%**.
  - Flag a warning if **Turn 2 or Turn 3 cache hit rate drops by more than 15 percentage points** (or falls below 70%).
- **Different OpenCode version or different model:**
  - Mark the row as a **Baseline Reset** rather than a regression, because host-level system prompt changes or model tokenizer differences make direct comparison invalid.

### 5.5 Persistent History Table

- Stored in a **visible documentation file** in the repository (never a hidden dot-directory), updated automatically by appending one row per pre-release run and committed alongside the release.
- The first row must come from an actual measured run; no synthetic placeholder rows are committed.

---

## 6. Release Workflow Integration

Add one lightweight step to the release checklist:

1. Run unit tests (Tier 1 guardrails execute automatically).
2. Run the pre-release live check command (Tier 2 executes 1 archived 3-turn run and prints comparison vs. previous baseline).
3. Review any warnings; if expected or clean, commit the newly appended history row with the release.
4. Publish the release.

---

## 7. Risks and Mitigations

| Risk | Impact | Mitigation |
| :--- | :--- | :--- |
| Host CLI JSON format omits cache-read tokens for a provider | Cache hit rate columns cannot be populated automatically | Verify field presence up front; degrade gracefully to Turn 1 input tokens + `N/A` for cache columns |
| Isolated config still inherits user-level OpenCode settings | Token counts include unrelated plugins or rules | Verify isolation against a clean environment and check that only this plugin is loaded |
| Fixture store gets edited during unrelated work | Historical comparisons silently break | Keep fixture dedicated and immutable; document any change as a baseline reset |
| Provider-side cache misses transiently | False warning on a single pre-release run | Tier 2 is warn-only; re-run once manually if an unexpected dip occurs |
