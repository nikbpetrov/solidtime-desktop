# solidtime-desktop fork — branch tracking & update guide

Fork of `solidtime-io/solidtime-desktop` (remote `upstream`); `origin` is nikbpetrov/solidtime-desktop.
This file and `READMEPUBLISH.md` are committed in the fork-infra commit, so every branch carries them. The rest of `.claude/` is gitignored.

## Branch model

| Branch | Base | Contents |
|---|---|---|
| `main` | `upstream/main` | + 1 fork-infra commit ("fork: add manual build workflow and maintenance notes") |
| `customizations/latest` | `main` | + 3 customization commits (see below) |
| `customizations/stable` | newest published non-beta tag (e.g. `v0.3.1`) | + the same 4 commits (fork-infra + 3 customizations) |

The 3 customization commits (in order, oldest first):
1. `fix: use empty base URL for OAuth token endpoint in dev mode` — `src/renderer/src/utils/oauth.ts`: under `npm run dev` only, requests `/oauth/token` from the dev server origin instead of the instance endpoint, so it needs a Vite proxy for that path. Packaged builds compile it out.
2. `feat: add global keyboard shortcuts and toggleTimer IPC channel` — Alt+Ctrl+C toggles window, Alt+Ctrl+T toggles timer; touches `src/main/index.ts`, all preload files, `src/renderer/src/utils/events.ts`.
3. `feat: add "This Week" time summary and toggleTimer UI handler` — `src/renderer/src/components/MainTimeEntryTable.vue`.

Branches are **rebased** (never merged) on top of their base, so history stays linear and pushes need `--force-with-lease`.

## Update procedure

```bash
# 1. Fetch upstream (refspec is standard now; it was once broken, tag-only)
git fetch upstream --tags --prune

# 2. Before reapplying, check whether upstream has addressed any customization.
#    If one is now upstream, drop/adjust its commit during the rebase and tell the user.
git log --oneline main..upstream/main -- src/renderer/src/utils/oauth.ts
git log --oneline -S globalShortcut main..upstream/main
git log --oneline -i --grep=week main..upstream/main

# 3. Optional safety net
git branch backup/customizations-latest-$(date +%Y%m%d) customizations/latest

# 4. main = upstream/main + fork-infra commit
git checkout main && git rebase upstream/main

# 5. customizations/latest = main + the 3 customization commits
#    (HEAD~3 is exact because latest is always main + 3 commits — update the
#    count here and in this doc if a customization commit is ever added/removed)
git checkout customizations/latest && git rebase --onto main HEAD~3

# 6. customizations/stable: reuse the conflict resolutions from latest by
#    replaying the whole 4-commit stack onto the newest published stable tag
STABLE_TAG=$(git tag --sort=-v:refname | grep -vi beta | head -1)
git branch -f customizations/stable customizations/latest
git rebase --onto "$STABLE_TAG" upstream/main customizations/stable
#    (a no-op when the tag is upstream/main itself: both branches are then the same commit)

# 7. Verify both customization branches
npm ci && npm run typecheck && npm run test:unit   # on each branch

# 8. Publish (rewritten history, hence force)
git push origin main customizations/latest customizations/stable --force-with-lease
```

Notes:
- "Published stable" = newest non-beta `vX.Y.Z` tag (check against GitHub releases if unsure). Step 6 assumes the tag is close to `upstream/main`; if upstream main has drifted far ahead of the tag, expect (reverse) conflicts and consider rebasing stable's stack directly onto the tag instead.
- Conflict hot spots seen so far: `.gitignore` (fork-infra vs upstream additions — keep both), `src/main/index.ts` `before-quit` handler (keep upstream structure, keep `globalShortcut.unregisterAll()` in the final cleanup), preload/event files (upstream adds adjacent handlers — keep both), `MainTimeEntryTable.vue` imports/`useTimer()` destructure (keep upstream's, add `continueLastTimer` + `listenForBackendEvent`). `useTimer` comes from `@solidtime/composables`; a rebase does not show it if `continueLastTimer` is renamed there, the typecheck does.
- Build/publish/install steps live in `.claude/READMEPUBLISH.md`.
