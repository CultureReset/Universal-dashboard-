# Universal-dashboard- (App catalog)

**What it is.** A tiny config repo: one JSON file, `catalog.json`, that is the list of apps shown in the App Store inside Paperclip. The repo name ("Universal-dashboard-") does not match its contents; there is no dashboard code here.

**What it does.** The App Store plugin in `CultureReset/saas-cybercheck` reads `catalog.json` from this repo's `main` branch, so a change to the file changes every workspace's store within about a minute (per the earlier README). A GitHub Action validates the file on every push.

**Status.** Working but empty. `catalog.json` is `{ "apps": [] }`. It has 2 commits, both from 2026-10-01. Nothing since.

## Where it fits

It belongs to the app-store design in the A NEXT GENT line: the store (in `saas-cybercheck`, a Paperclip plugin) lists apps described by "Modular app manifests", the format used by `CultureReset/App-build-` (`src/lib/modules/spec.ts`). I did not open those repos. Apps are descriptions (fields, lists, settings, permissions), not code. The first commit filled the catalog with ten built-in Modular apps (such as Listings), and the second commit emptied it again because the apps "were added without being asked for"; the store contents are meant to be the owner's call.

## How it works

1. The store fetches `catalog.json` from `main`.
2. To publish an app, add an entry with a unique kebab-case `id`, a `version` and the rest of the manifest.
3. To push an update, change the entry and raise its `version`. Workspaces see "Update available"; if the new version asks for a permission not yet granted, the owner must accept it first.
4. To remove an app, delete its entry. Workspaces that have it keep it, marked "no longer in the store, still works".
5. `.github/workflows/check.yml` checks out this repo and `CultureReset/saas-cybercheck`, then runs `node .store/dist/check-catalog.js catalog.json` on Node 24. A broken entry is skipped by the store rather than breaking it.

## What's inside

| Path | Contents |
|---|---|
| `catalog.json` | `{ "apps": [] }`, no apps listed |
| `.github/workflows/check.yml` | catalog validation on every push and pull request |
| `README.md` | this file (replaces the earlier README about publishing apps; its instructions are kept above) |

## Run / deploy

No build and no server. To validate locally:

```bash
git clone https://github.com/CultureReset/saas-cybercheck ../saas-cybercheck
node ../saas-cybercheck/dist/check-catalog.js catalog.json
```

No env vars. The workflow needs the checker's `dist/` folder to exist in `saas-cybercheck`; I did not verify that it does.

## Last month

No commits since 2026-11-07. Full history: 2026-10-01 add the catalog with 10 Modular app manifests (about 1,100 lines) plus the check workflow and README; 2026-10-01 empty the catalog.

## Gaps and risks

- The catalog is empty, so the store lists nothing from here.
- The name does not describe the content; easy to confuse with the dashboard repos.
- The check depends on a built `dist/check-catalog.js` in another repo, which can break this repo's CI if that repo changes.
- The ten removed manifests can still be recovered from commit `11ed704`.
- No secrets.
