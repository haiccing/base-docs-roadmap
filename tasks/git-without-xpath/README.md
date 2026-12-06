# `git-without-xpath`: the folder walk out of `mycelium-xpath`, into `mycelium-git`

`mycelium-git` without `mycelium-xpath`: storage depends on nothing of ours.

## Where it stands

- **Where it stands** (2026-12-05): parked by the human, its plan and
  its opening cold review kept (not signed off: five musts, among them
  the README check's mode and the copies the packages carry). Off the
  boot's path: the minimal boot does folder operations only and carries
  no `mycelium-git`. A pending required change, taken up when
  `mycelium-git` is dealt with.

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
