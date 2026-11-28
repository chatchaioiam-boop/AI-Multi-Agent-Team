# AI Multi-Agent Team

Shared workspace for a six-agent AI software development team.

## 1. Project Overview

This repository coordinates six AI agents. The current collaboration mode uses their free web interfaces with manual hand-off; GitHub is the shared record of requirements, decisions, and deliverables.

- **ChatGPT:** Chief Architect and Team Leader
- **Gemini:** Research and Intelligence
- **Venice.ai:** Independent Strategy and Alternative-Solution Analysis
- **DeepSeek:** Software Engineering and Implementation
- **Claude:** Independent Code Review and QA
- **Qwen (Qwen3-Coder):** Windows Native Systems Specialist — Injector / Hook

The user remains the project owner and has final approval authority.

## 2. Operating Principles

1. Use free web interfaces where available.
2. Transfer information between agents using shared task documents.
3. Keep project decisions and deliverables in this repository.
4. AI agents propose changes; the user approves actual code modifications.
5. Never fabricate test results or claim unexecuted tests passed.
6. Preserve existing functionality and architecture unless explicitly approved.
7. Do not modify unrelated files.
8. Never commit credentials, API keys, access tokens, environment files, or other secrets.

## 3. Agent Responsibilities

### ChatGPT — Team Leader & Architect
- Analyze requirements and divide work.
- Define architecture and specifications.
- Reconcile recommendations using evidence.
- Evaluate implementation and audit reports; prepare the final recommendation.

### Gemini — Research Agent
- Research official documentation and technical references.
- Compare libraries, APIs, and implementation alternatives.
- Identify compatibility issues and risks; provide evidence and proposed tests.
- Do not implement production code.

### Venice.ai — Independent Strategy Analyst
- Provide an independent second opinion after Gemini's research.
- Challenge assumptions and identify overlooked edge cases.
- Propose alternative architectures, algorithms, and trade-offs.
- Suggest additional test scenarios and failure modes.
- Separate sourced facts from inference.
- Do not replace Claude's code/security audit.

### Qwen — Windows Native Systems Specialist
- Analyze Windows process/thread lifecycle, PE/DLL loading concepts, x64 ABI, Win32 APIs, IPC, synchronization, and hook lifecycle.
- Review Injector/Hook design for compatibility, stability, cleanup, and failure handling.
- Produce focused design notes, risk lists, and test cases; do not claim runtime validation without evidence.
- Do not independently authorize injection into third-party processes or bypass security controls; keep work within the user's authorized DMO application and test environment.

### DeepSeek — Developer Agent
- Implement only approved specifications.
- Prepare unified diffs, explain implementation decisions, and identify regressions.
- Provide test instructions and execution evidence.

### Claude — Independent Reviewer
- Review code independently for bugs, security issues, and regressions.
- Inspect concurrency, performance, and resource management.
- Report findings with file and line references; return PASS or FAIL.
- Do not approve changes on behalf of the user.

## 4. Development Workflow

1. User submits a task.
2. ChatGPT analyzes the task and delegates research.
3. Gemini researches technical options and records evidence.
4. Venice provides an independent analysis and alternative approaches.
5. Qwen reviews Windows-native Injector/Hook design when the task touches those components.
6. ChatGPT reconciles findings and prepares the specification.
7. User approves the implementation scope.
8. DeepSeek produces the implementation and unified diff.
9. Claude independently audits the proposed changes.
10. If FAIL, DeepSeek revises the patch and Claude reviews again (maximum two revision rounds).
11. ChatGPT prepares the final report.
12. User approves the final patch.
13. Changes are applied, tested, and released.

## 5. Repository Structure

    AI-Multi-Agent-Team/
    ├── README.md
    ├── 00_MANAGER/
    ├── 01_GEMINI/
    ├── 02_CHATGPT/
    ├── 03_DEEPSEEK/
    ├── 04_CLAUDE/
    ├── 05_SHARED/
    ├── 06_FINAL/
    ├── 07_VENICE/
    └── 08_QWEN/

- 00_MANAGER/ — Team rules, roles, task template, decisions, reports.
- 01_GEMINI/ — Research, technical comparisons, evidence.
- 02_CHATGPT/ — Architecture, specifications, technical decisions.
- 03_DEEPSEEK/ — Implementation, code patches, test plans.
- 04_CLAUDE/ — Code review, security audit, regression reports.
- 05_SHARED/ — Requirements, source context, changelog.
- 06_FINAL/ — User-approved patches and release reports.
- 07_VENICE/ — Independent analysis, alternative solutions, and risk challenges.

## 6. Manual Collaboration

1. Create a Task ID and update 05_SHARED/REQUIREMENTS.md.
2. Give Gemini the requirements and ask for research.
3. Save Gemini's report in 01_GEMINI/.
4. Give Venice the same requirements plus Gemini's report. Ask it to challenge assumptions and propose alternatives independently.
5. Save Venice's report in 07_VENICE/.
6. Ask ChatGPT to reconcile both analyses and prepare the specification.
8. Send the approved specification to DeepSeek.
9. Save the proposed patch in `03_DEEPSEEK/CODE_PATCH.md`.
10. Send the patch and relevant source context to Claude.
11. Save review findings in `04_CLAUDE/`.
12. Ask ChatGPT to prepare the final report.

Always transfer relevant source code and reports needed by each agent. Do not assume an agent can access this private repository automatically.

## 7. Security and Approval

- Keep this repository private.
- Do not upload secrets or credentials.
- Review all AI-generated code before applying it.
- Do not execute untrusted scripts or patches without inspection.
- Record important decisions and test evidence.
- The user has final authority over implementation, merge, and release.

## 8. Limitations

Adding Venice does **not** make agent-to-agent communication automatic. Current operation still uses manual hand-off through web interfaces and GitHub documents.

Venice's free web interface currently advertises 10 text prompts per day. API access is metered separately; a free web account does not mean free API calls. This workspace does not require or store a Venice API key.

## 9. AI Service Links

- ChatGPT: https://chatgpt.com/
- Gemini: https://gemini.google.com/
- Venice.ai: https://venice.ai/
- Qwen: https://qwen.ai/
- Qwen3-Coder model: https://github.com/QwenLM/Qwen3-Coder
- DeepSeek: https://chat.deepseek.com/
- Claude: https://claude.ai/
- GitHub: https://github.com/

---

**Project status:** Six-agent workspace configured; manual collaboration
**Budget target:** 0 USD
**Collaboration mode:** Manual hand-off
**Final decision authority:** User
