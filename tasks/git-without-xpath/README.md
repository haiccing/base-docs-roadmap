# `git-without-xpath`: the folder walk out of `mycelium-xpath`, into `mycelium-git`

`mycelium-git` without `mycelium-xpath`: storage depends on nothing of ours.

## Where it stands

- **Where it stands** (2026-12-06): done, as step 1a of the
  deployment of `base-docs-uri` (the runtime and the unpacking commit
  through `mycelium-git`): the walk `mycelium-git`'s own (`lib/repo.js`,
  `walk`), `mycelium-xpath` the query alone; its brief reviewed on
  Fable, built by an agent from cold, closed by its closing review on
  Opus. With the active list, only the active packages were rebuilt:
  `mycelium-xpath` left them; the released packages keep their
  copies.

## Settled

- **A bad dependency** (the human): `mycelium-git` imports
  `mycelium-xpath`; storage depends on the query layer.
- **Decoupled** (the human): the select `openRepo` uses conforms to git
  and filesystem folders (branch names split on `/`, a git tree a
  folder, a blob a file, a name matched exactly, `*` every entry); a
  folder walk, not XPath. It moves into `mycelium-git`; `mycelium-xpath`
  keeps the query alone.

## Where

- `mycelium-git/lib/repo.js`: `openRepo`, its `select`, `node`, `read`,
  `find` through `mycelium-xpath`'s `select`; the module's only import
  of ours.
- `mycelium-xpath/lib/xpath.js`: `select`, `objectChildren`; imported by
  `mycelium-git` alone, outside its own test (`test/xpath.test.js`).
- `mycelium-git/test/contract.js`: `query` of `mycelium-xpath` over the
  repository's tree.
- Both modules' principal: `base-package-runtime`.
