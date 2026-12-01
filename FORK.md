# About this fork

This is Uthman's fork of [pingdotgg/t3code](https://github.com/pingdotgg/t3code).

- `origin` = https://github.com/utty10stark/t3code (this fork; push here)
- `upstream` = https://github.com/pingdotgg/t3code (the original; never push here)

## Rules for every change (people and agents)

1. **Commit every change.** No change stays uncommitted at the end of a task.
2. **Say why.** The commit message's first line says what changed; the body says
   **why** it was made (the problem, the goal, or the request behind it).
3. **Log it.** Add an entry to the [Change log](#change-log) below in the same commit:
   date, what, and why, one or two lines each.
4. **Push it.** Every commit is pushed to `origin` right away. The
   `.vite-hooks/post-commit` hook does this automatically; if it prints a
   `push ... FAILED` warning, fix it and push by hand.

Commit message example:

```
Add dark sidebar option to settings

Why: the default sidebar is too bright for late-night use; this adds a
toggle instead of changing the default for everyone.
```

## Running it

```sh
vp i          # install dependencies (needs Vite+: curl -fsSL https://vite.plus | bash)
vp run dev    # server + web; open the pairingUrl it prints
```

Dev data lives in `~/.t3/dev`, separate from an installed T3 Code (`~/.t3/userdata`).

## Pulling in updates from the original

```sh
git fetch upstream
git merge upstream/main
git push
```

## Change log

Newest first.

- **2026-12-01** Forked `pingdotgg/t3code`, cloned it, installed dependencies, and
  added this file plus an auto-push `post-commit` hook.
  **Why:** start a personal fork of T3 Code with a written record of every change
  and why it was made, with everything backed up on GitHub.
