# rea-clone-to-sheets

A skill (SKILL.md) that tells an AI agent with REA installed to reverse engineer a program and rebuild it on Google Sheets plus a Google Apps Script web app.

## Use
1. Put SKILL.md where your agent loads skills, or paste its body as the prompt.
2. Replace the TARGET PROGRAM placeholder with the program name, link or installer.
3. The agent works in four phases: Discover, Plan, Build, Verify, and reports after each.

## Notes
- Scope is limited to open-source software, software you own, or software you are licensed to inspect.
- REA is built for closed binaries and apps. For open-source targets the agent reads the source directly.
- Never put API keys in code. Keep them in Script Properties via a Settings screen.

## Deliverables
Web app URL, Sheet link, CHECKLIST.md (done / partial / missing), FEATURES.md, SCHEMA.md, PLAN.md, and a short Arabic usage guide.
