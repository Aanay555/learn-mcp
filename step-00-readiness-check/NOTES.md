# Step 00 — Stockroom readiness check

[My fork](https://github.com/Aanay555/learn-mcp) · Branch `main` · [Step instructions](README.md)

## My Windows setup

| Tool | Version observed |
| --- | --- |
| Node.js | v24.24.0 |
| npm | 11.21.3 |
| Git | 2.56.1.windows.2 |
| Cloudflare CLI | 1.1.0 |
| OpenCode CLI | 1.19.6 |
| Claude Code CLI | 2.1.337 (installed) |

PowerShell blocked the unsigned npm and npx scripts. I used `npm.cmd` and `npx.cmd` without changing the execution policy. OpenCode ran `npx.cmd --no-install cf --version` in my fork. The CLI will let my agent run local Worker development commands and request approval for deployment.

## Readiness checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | PASS | Step 00 §1 and my Git output. I reviewed the diff manually. Commit dd5af8a (step-00: readiness check) and annotated tag step-00-done were pushed; the remote commit and tag target were verified. |
| 2. Terminal | PASS (OpenCode) | Step 00 §2 and my terminal output. Node.js v24.24.0, npm 11.21.3, Git 2.56.1.windows.2 and Cloudflare CLI 1.1.0 verified. The environment variable test passed. |
| 3. Reading TypeScript | Yes, after practice | I reviewed lessons 14.4 and 14.5 and completed their quizzes with final scores of 3/3 and 4/4. I learned schema validation, integer constraints and the difference between schema and business rules. |
| 4. HTTP, JSON and APIs | Yes | Step 00 §4 and the GitHub API response. I found 200 OK, application/json with UTF-8 encoding, and main as the default branch. A missing repository would return 404. |
| 5. SQL basics | Yes, after practice | I reviewed lessons 19.2 and 19.3 and completed their quizzes with final scores of 8/8 and 8/8. I learned primary and foreign keys, JOIN, WHERE, GROUP BY, SUM and SQL equality comparisons. |
| 6. Keeping secrets safe | Yes | Step 00 §6 and the .gitignore rules. Local secrets belong in .dev.vars. I use placeholders in .dev.vars.example and rotate exposed keys immediately. |
| 7. Working with Claude | Partial | Step 00 §7 and the official zero-cost workflow. Five Claude skills installed. Claude ran work-checker (38/38 passed) and practice-questions (29/29 passed) in its sandbox. Remote Streamable HTTP deployment model identified. Claude could read project context but could not access my Windows folder. OpenCode local repository access verified. Claude-specific requirements remain unverified. |

## Agent permissions and evidence

I followed the [zero-cost workflow](../docs/quratulain-zero-cost-ai-workflow.md) for local coding assistance. Claude reported that work-checker passed 38/38 tests and practice-questions passed 29/29 in its sandbox. Its separate book connectivity check failed.

- **Allowed** — I observed git status --short run automatically.
- **Ask first** — I approved git rev-parse --show-toplevel. I review edits, installs, deployments and migrations before approving them.
- **Never** — Agents must not handle secret values or commit, tag or push. OpenCode automatically rejected git push --help. This checked one command pattern. Other restrictions remain untested.

I manually reviewed the changes, committed NOTES.md, created the step-00-done tag and pushed both to my GitHub fork. I verified that the remote tag points to commit dd5af8a. The remaining items are reviewing the linked lessons for initially missed checks and confirming the outstanding Claude-specific requirements under the zero-cost workflow.

## Personal reflection

I learned to run CMD commands and install packages and software. Using free tiers so far has made me excited to finish this project.  
At first, I could barely follow the hackathon instructions. Sharing the documentation and working through one unfamiliar command or test at a time helped me understand what I was doing.  
Next, I want to learn how to build and test my first MCP server on my own. I can’t wait to see the finished Stockroom app in action, and I hope to win the hackathon.
