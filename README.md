# AI Multi-Agent Team

Shared workspace for a four-agent AI software development team.

## 1. Project Overview

This repository coordinates four AI agents through a manual workflow.

- **ChatGPT:** Chief Architect and Team Leader
- **Gemini:** Research and Intelligence
- **DeepSeek:** Software Engineering and Implementation
- **Claude:** Independent Code Review and QA

The user remains the project owner and has final approval authority.

## 2. Operating Principles

1. Use the free web interfaces of the AI services.
2. Transfer information manually between agents.
3. Keep project decisions and deliverables in this repository.
4. AI agents propose changes; the user approves actual code modifications.
5. Never fabricate test results or claim unexecuted tests passed.
6. Preserve existing functionality and architecture unless explicitly approved.
7. Do not modify unrelated files.
8. Never commit API keys, passwords, access tokens, `.env` files, or other secrets.

## 3. Agent Responsibilities

### ChatGPT — Team Leader & Architect

- Analyze user requirements.
- Divide work between agents.
- Define architecture and technical specifications.
- Resolve conflicting recommendations using evidence.
- Review implementation and audit reports.
- Prepare the final recommendation for user approval.

### Gemini — Research Agent

- Research official documentation and technical references.
- Compare libraries, APIs, and implementation alternatives.
- Identify compatibility issues and technical risks.
- Provide evidence, references, and proposed tests.
- Do not implement production code.

### DeepSeek — Developer Agent

- Implement only approved specifications.
- Prepare unified diffs.
- Explain implementation decisions.
- Identify potential regressions.
- Provide test instructions and execution evidence.

### Claude — Independent Reviewer

- Review code independently.
- Identify bugs, security issues, and regressions.
- Inspect thread safety, performance, and resource management.
- Report findings with file and line references.
- Return PASS or FAIL.
- Do not approve changes on behalf of the user.

## 4. Development Workflow

1. User submits a task.
2. ChatGPT analyzes and delegates research.
3. Gemini researches technical options.
4. ChatGPT prepares the specification and decision.
5. User approves the implementation scope.
6. DeepSeek produces the implementation and unified diff.
7. Claude independently audits the proposed changes.
8. If FAIL, DeepSeek revises the patch and Claude reviews again (maximum two revision rounds).
9. ChatGPT prepares the final report.
10. User approves the final patch.
11. Changes are applied, tested, and released.

## 5. Repository Structure

```text
AI-Multi-Agent-Team/
├── README.md
├── 00_MANAGER/
├── 01_GEMINI/
├── 02_CHATGPT/
├── 03_DEEPSEEK/
├── 04_CLAUDE/
├── 05_SHARED/
└── 06_FINAL/
```

- `00_MANAGER/` — Team rules, roles, task template, decisions, reports.
- `01_GEMINI/` — Research, technical comparisons, evidence.
- `02_CHATGPT/` — Architecture, specifications, technical decisions.
- `03_DEEPSEEK/` — Implementation, code patches, test plans.
- `04_CLAUDE/` — Code review, security audit, regression reports.
- `05_SHARED/` — Requirements, source context, changelog.
- `06_FINAL/` — User-approved patches and release reports.

See the Markdown files inside each directory for working templates.

## 6. Manual Collaboration

For each task:

1. Create a Task ID.
2. Update `05_SHARED/REQUIREMENTS.md`.
3. Give Gemini the requirements and ask for research.
4. Copy Gemini's report into `01_GEMINI/`.
5. Ask ChatGPT to prepare the specification and decision.
6. Send the approved specification to DeepSeek.
7. Copy the proposed patch into `03_DEEPSEEK/CODE_PATCH.md`.
8. Send the patch and relevant source context to Claude.
9. Copy review findings into `04_CLAUDE/`.
10. Ask ChatGPT to prepare the final report.

Always transfer the relevant source code and reports needed by each agent. Do not assume an agent can access this private repository automatically.

## 7. Security and Approval

- Keep this repository private.
- Do not upload secrets or credentials.
- Review all AI-generated code before applying it.
- Do not execute untrusted scripts or patches without inspection.
- Record important decisions and test evidence.
- The user has final authority over implementation, merge, and release.

## 8. Limitations

This project uses manual collaboration through free web interfaces. It does not provide automatic agent-to-agent communication, guaranteed availability, or unlimited free usage.

API-based automation is outside the current zero-cost design.

## 9. AI Service Links

- ChatGPT: https://chatgpt.com/
- Gemini: https://gemini.google.com/
- DeepSeek: https://chat.deepseek.com/
- Claude: https://claude.ai/
- GitHub: https://github.com/

---

**Project status:** Workspace setup in progress
**Budget target:** 0 USD
**Collaboration mode:** Manual
**Final decision authority:** User