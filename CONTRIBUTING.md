# Contributing

## Development

```sh
bun install
bun run test      # unit tests
bun run test:e2e  # builds test/apps/websocket, checks it in production and under vite dev
bun run check     # tsc
bun run lint      # oxfmt
```

## How the fork tracks upstream

The adapter lives in `packages/adapter-bun` of the `sveltejs/kit` monorepo, which a GitHub fork
can't follow. Instead, this repository's history is that directory extracted with
`git subtree split`, with the fork's commits on top. The split is deterministic, so running it on a
newer `sveltejs/kit` reproduces the same commits plus the new ones, and upstream releases merge in
like any other branch.

| Branch                 | Content                                                                      |
| ---------------------- | ---------------------------------------------------------------------------- |
| `upstream-adapter-bun` | Upstream's split history, up to its latest release. Never edit it.           |
| `sync/upstream`        | `main` with the latest upstream release merged in, opened as a pull request. |

## Syncing an upstream release

The **Sync upstream** workflow runs every Monday, or on demand from the Actions tab:

1. `scripts/sync-upstream.sh` points `upstream-adapter-bun` at the split of the latest
   `@sveltejs/adapter-bun@*` tag, and the workflow pushes it.
2. It merges that branch into `sync/upstream` and sets the version to `<upstream version>-ws.1`
   with `scripts/fork-version.js`, which also resolves the `version` conflict in `package.json`.
3. It runs the tests and opens a pull request.

Check upstream's `CHANGELOG.md` in the pull request for breaking changes, then merge it: that
publishes the release.

### When the merge conflicts

The pull request is still opened, titled `(conflicts)`, with `sync/upstream` holding upstream's
release alone. Resolve it in GitHub's conflict editor, or locally:

```sh
git fetch origin
git switch --detach origin/main
git merge origin/sync/upstream
# fix the conflicts, keeping main's version in package.json
UPSTREAM_BRANCH=origin/upstream-adapter-bun bun scripts/fork-version.js
git commit --all
git push origin HEAD:sync/upstream
```

The CI then tests the result. Later runs leave `sync/upstream` alone until upstream releases
again, which replaces the branch.

## Releasing

1. Bump `-ws.<n>` in `package.json`.
2. Push to `main`.

The **Release** workflow runs the tests, publishes any version that isn't on npm yet, with npm
trusted publishing (OIDC, no token) and provenance, then creates the `v<version>` GitHub release
with notes generated from the merged pull requests.

`CHANGELOG.md` is upstream's: don't edit it.
