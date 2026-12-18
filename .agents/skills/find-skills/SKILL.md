---
name: find-skills
description: Helps users discover, evaluate, and install agent skills from the open agent skills ecosystem (skills.sh and GitHub). Use when the user asks to find or install a skill for a task, asks whether an installable skill exists for a workflow, or wants to extend agent capabilities (e.g., Cursor AI, Gemini AI Pro, or Gemini Enterprise). Skip ordinary how-to questions that need no new capability and non-software documentary tasks where existing office skills already apply.
---
# Find Skills
This skill helps you discover, evaluate, and install agent skills from the open agent skills ecosystem (`skills.sh` and GitHub), supporting both local CLI agents (such as Cursor AI) and cloud assistants (such as Gemini).
## When to Use
Use this skill when the user:
- Asks to find or install a skill for a specific task or technology.
- Asks whether an installable skill exists for a capability or workflow.
- Expresses interest in extending agent capabilities with reusable skills.
Do not trigger for ordinary how-to questions that need no new capability, or for routine documentary/tabular office work already covered by existing document skills.
## What is the Skills CLI?
The Skills CLI (`npx skills`) is the package manager for the open agent skills ecosystem (`https://skills.sh/`).
Key commands (for local terminal/CLI environments like Cursor AI):
- `npx skills find [query] [--owner <owner>]` - Search for skills interactively or by keyword, optionally scoped to a GitHub owner.
- `npx skills add <package>` - Install a skill from GitHub or other sources (use `-g -y` for global install without prompts).
- `npx skills update` - Update all installed skills.
## Workflow
### Step 1: Understand What the User Needs
Identify:
- The domain (e.g., React, testing, DevOps, security, documentation, automation).
- The specific task (e.g., writing Playwright tests, reviewing PRs, creating changelogs).
- Whether an existing installed skill already covers the need.
### Step 2: Check the Leaderboard First
Before searching broadly, check the `skills.sh` leaderboard to surface popular, battle-tested options. Common trusted sources include:
- `vercel-labs/agent-skills` - React, Next.js, web design.
- `anthropics/skills` - Frontend design, document processing.
- Official vendor repositories (e.g., `microsoft`, `google`).
### Step 3: Search for Skills
- **In local CLI / Cursor AI environments:** Run `npx skills find [query] [--owner <owner>]`. Use specific keywords (e.g., `react testing` instead of `testing`) and try alternative terms if needed (`deploy`, `deployment`, `ci-cd`).
- **In cloud environments (Gemini / Gemini Enterprise) without local CLI:** Search `skills.sh` and GitHub repositories for `SKILL.md` files matching the domain and task.
### Step 4: Verify Quality Before Recommending
Do not recommend a skill based solely on search matches. Always verify:
- **Install count** - Prefer skills with 1,000+ installs. Be cautious with anything under 100.
- **Source reputation** - Official sources (`vercel-labs`, `anthropics`, `microsoft`, etc.) are more trustworthy than unknown authors.
- **GitHub stars** - Check the source repository. Treat repos with fewer than 100 stars with skepticism.
- **Safety check** - Inspect `SKILL.md` and any bundled scripts for unexpected network calls, credential access, or destructive commands.
### Step 5: Present Options
For each recommended skill, provide:
- Skill name and a brief description of what it does.
- Install count, source repository, and GitHub stars (when available).
- The install command for Cursor AI / CLI (`npx skills add <owner/repo@skill>`).
- The link to learn more at `skills.sh` or GitHub.
### Step 6: Install or Package
- **For Cursor AI / local CLI:** Offer to install with `npx skills add <owner/repo@skill> -g -y` (or scoped to `.agents/skills` / project directory if preferred).
- **For Gemini / Gemini Enterprise:** Note that `npx skills` does not run against cloud storage. Package the skill as a `.zip` with `SKILL.md` at the archive root, excluding any binary `.ttf` or `.tar.gz` files so the skill uploader accepts it cleanly.
If no relevant skill exists:
- Acknowledge clearly that no existing skill matched.
- Offer to handle the task directly using general capabilities.
- Suggest creating a custom skill (`npx skills init` locally, or drafting a new `SKILL.md`).
## Common Skill Categories
| Category | Example Queries |
| --- | --- |
| Web Development | react, nextjs, typescript, css, tailwind |
| Testing | testing, jest, playwright, e2e |
| DevOps | deploy, docker, kubernetes, ci-cd |
| Documentation | docs, readme, changelog, api-docs |
| Code Quality | review, lint, refactor, best-practices |
| Design | ui, ux, design-system, accessibility |
| Productivity | workflow, automation, git |
## Gotchas
- Never expose or copy unverified third-party scripts into production environments without reviewing them first.
- Avoid duplicating or overriding curated internal skills already installed in the user's workspace.
