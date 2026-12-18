# skills-sdd-mcp-testing

Repertorio de Skills para Arquitectura SDD, Construcción de Servidores MCP (Python FastMCP / TypeScript), Testing E2E con Playwright y Co-Autoría de Especificaciones.

## Skills Incluidas (15)

| Skill (`SKILL.md`) | Descripción y Disparador | Comando Upstream (`npx skills`) |
| :--- | :--- | :--- |
| `mcp-builder` | Step-by-step guide for designing, building, and testing Model Context Protocol (MCP) servers in Python (FastMCP) or TypeScript (@modelcontextprotocol/sdk). | `npx skills add anthropics/skills --skill mcp-builder` |
| `webapp-testing` | Toolkit for interacting with and testing local web applications using Python Playwright: verify UI behavior, capture screenshots, and inspect browser console logs. | `npx skills add anthropics/skills --skill webapp-testing` |
| `doc-coauthoring` | Guide users through a structured three-stage workflow for co-authoring technical specs, RFCs, PRDs, proposals, and decision documents. | `npx skills add anthropics/skills --skill doc-coauthoring` |
| `find-skills` | Helps users discover, evaluate, and install agent skills from the open agent skills ecosystem (skills.sh and GitHub). | `npx skills add felipeponce926-max/skills-sdd-mcp-testing --skill find-skills` |
| `skill-creator` | Create new skills, modify and improve existing skills, and measure skill performance. | `npx skills add anthropics/skills --skill skill-creator` |
| `agent-browser` | Browser automation CLI for AI agents (navigate, forms, screenshots, scrape, QA). | `npx skills add vercel-labs/agent-browser` |
| `systematic-debugging` | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes. | `npx skills add obra/superpowers --skill systematic-debugging` |
| `verification-before-completion` | Use when about to claim work is complete — requires verification evidence before success claims. | `npx skills add obra/superpowers --skill verification-before-completion` |
| `security-and-hardening` | Hardens code against vulnerabilities (input handlers, auth, data flows). | `npx skills add addyosmani/agent-skills --skill security-and-hardening` |
| `code-review-and-quality` | Conducts multi-axis code review before merging changes. | `npx skills add addyosmani/agent-skills --skill code-review-and-quality` |
| `security-threat-model` | Repository-grounded threat modeling (trust boundaries, assets, abuse paths). | `npx skills add openai/skills --skill security-threat-model` |
| `security-best-practices` | Language/framework security best-practice reviews on explicit request. | `npx skills add openai/skills --skill security-best-practices` |
| `semgrep` | Runs Semgrep security scans with ruleset selection, SARIF merge, and scan modes. | `npx skills add trailofbits/skills --skill semgrep` |
| `differential-review` | Security-focused differential review of code changes. | `npx skills add trailofbits/skills --skill differential-review` |
| `audit-context-building` | Build codebase context (assumptions, guarantees, dependencies) before hunting bugs. | `npx skills add trailofbits/skills --skill audit-context-building` |

## Cómo usar este repositorio en Cursor AI y Gemini CLI

1. **Instalación directa desde tu repositorio en cualquier proyecto nuevo:**
   ```bash
   npx skills add felipeponce926-max/skills-sdd-mcp-testing --all
   ```
2. **Instalación global en tu equipo (disponible en todos tus proyectos de Cursor):**
   ```bash
   npx skills add -g felipeponce926-max/skills-sdd-mcp-testing --all
   ```
3. **Estructura incluida:**
   - `skills/<skill>/SKILL.md`: Estructura estándar para distribución con `npx skills` y `gemini skills install`.
   - `.agents/skills/<skill>/SKILL.md` y `.cursor/skills/<skill>/SKILL.md`: Detección inmediata al abrir el repositorio en Cursor AI o Antigravity/Gemini CLI.
