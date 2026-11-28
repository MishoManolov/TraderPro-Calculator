# TraderPro-Calculator: agent instructions

Purpose: a Manifest V3 Chrome extension that reads buy and rebalance-to-% signals and sizes positions. Plain scripts loaded by the browser: no build step, no bundler, no package.json, no test framework. CLAUDE.md has the module system (a single global TPS namespace, load order from manifest.json) and the non-negotiable constraints: never hardcode a secret, and do not add a build step.

There are no tests, linter or build step, so a change is agreed as a plan first. `shared/classify.js` and
`shared/sizing.js` are pure and carry the money maths: explain any change to a calculation in the pull
request. `manifest.json` (permissions and host permissions) and the publishing files are changed by people
only.

Definition of done: all scripts parse and the behaviour described in README.md still holds.

## Checks

The one automated check, that every script still parses, passed on 2026-11-28:

```bash
sh -c 'find . -name "*.js" -not -path "./.git/*" -not -path "./node_modules/*" -print0 | xargs -0 -n1 node --check'
```

## Protected paths

Ask the owner before changing any of these. The list is **not yet enforced** by any tool.

- `.factory/**` (this folder no longer exists)
- `manifest.json`
- `PUBLISHING.md`
- `store-assets/**`
- `.claude/**`
