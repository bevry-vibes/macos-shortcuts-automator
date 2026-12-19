# automate.md

Local application of the bevry-vibes skills [automate.md](https://github.com/bevry-vibes/skills/blob/main/automate.md) — see the upstream [local tweaks pattern](https://github.com/bevry-vibes/skills#local-tweaks-pattern).

## this project's tweaks

- This repository records a 2026 session that granted System & App Protection Override (then called Accessibility) and Screen Recording to the agent harness. That was a development-time exception. Do not repeat it. For new runs, build a task-specific helper app, sign it with a stable identity, and grant only that app.
- Never grant System & App Protection Override or Screen Recording to Terminal, Ghostty, Hermes, or any general harness for a new run.
- The historical scripts under `scripts/` call `osascript` and PyObjC from the agent shell. They are reference material, not a permission recipe.
- The UI automation lessons in `DESIGN.md` remain valid. Run them from the task-specific helper app.
