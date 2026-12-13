# Working rules for AI agents (Claude Code, Codex)

These rules apply to every session in this repository. Follow them without being asked.

## Branches: `main` must always show the latest finished work

The default branch is what visitors and recruiters see on GitHub. It must never fall behind.

1. **At the start of a session**, sync with the default branch first (`git fetch origin` and start from, or rebase onto, the latest default branch). Never start from an old branch.
2. **Work on your own branch** if the environment requires it. That is fine.
3. **When the work is finished**, bring it into the default branch in the same session:
   - open a pull request from your branch to the default branch and merge it; or
   - if you cannot open or merge pull requests, merge your branch into the default branch locally and push it.
4. **Never end a session with finished work only on a working branch.** If something is not finished, say so clearly in your final message and list what is still missing on the working branch.
5. Never force-push to the default branch and never rewrite its history.
6. After merging, you may delete the working branch.

## Documentation must match the code

- `README.md` (English) and `README.it.md` (Italian) describe the current app. When you add, change or remove a feature, update **both** in the same session.
- Never describe a feature in the README that is not in the default branch.

## Project-specific rules (Decondition)

- The app is a static, offline web app (`index.html`, `sw.js`, `manifest.webmanifest`). When you change app files, bump the cache version in `sw.js` so installed apps receive the update.
- Keep it fully offline: no external servers, no tracking. User data stays on the device.

## Final check before ending a session

- [ ] Work merged into the default branch and pushed
- [ ] App tested in the browser (works offline after reload)
- [ ] `README.md` and `README.it.md` updated if features changed
- [ ] Final message tells the owner what changed, in Italian
