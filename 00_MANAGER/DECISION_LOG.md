# TECHNICAL DECISION LOG

This file records important technical decisions made by the AI Multi-Agent Team.

## Decision Records

### DECISION-001 — Centralized GitHub Workspace

**Status:** Accepted

**Decision:** Use this repository as the central workspace for all four AI agents.

**Reason:**
- Maintain a shared source of truth.
- Preserve research, specifications, patches, and reviews.
- Support multiple independent software projects.
- Track changes and decisions through Git history.

### DECISION-002 — Manual AI Collaboration

**Status:** Accepted

**Decision:** Agents collaborate through manual transfer of information using their respective web interfaces and GitHub.

**Reason:**
- Zero API cost.
- No server or local infrastructure required.
- Works through a standard web browser.
- User retains control over all information transfers.

**Limitation:** AI agents do not automatically communicate with each other.

### DECISION-003 — User-Controlled Production Changes

**Status:** Accepted

**Decision:** AI agents may propose patches but cannot independently modify or release production code.

**Reason:**
- Prevent unauthorized changes.
- Preserve working functionality.
- Ensure human approval before integration.

### DECISION-004 — Evidence-Based Technical Decisions

**Status:** Accepted

**Decision:** Resolve disagreements using explicit user requirements, actual source code, test evidence, and official documentation.

**Reason:**
- Avoid decisions based on majority opinion.
- Reduce unsupported technical assumptions.
- Improve correctness and traceability.

### DECISION-005 — Independent Code Review

**Status:** Accepted

**Decision:** Claude performs an independent review of DeepSeek's proposed patches.

**Reason:**
- Detect implementation defects.
- Identify security and regression risks.
- Provide an independent quality gate.

---

## New Decision Template

### DECISION-XXX — [Decision Title]

**Date:** [YYYY-MM-DD]

**Status:** Proposed / Accepted / Rejected / Superseded

**Context:**
[Describe the problem or situation.]

**Options Considered:**
1. [Option A]
2. [Option B]

**Decision:**
[Describe the selected approach.]

**Reason:**
[Explain the supporting evidence.]

**Risks:**
[Identify known limitations.]

**Approved By:**
[User / Pending]

**Related Tasks:**
[TASK-ID]
