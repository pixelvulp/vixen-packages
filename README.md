# vixen-packages

## Submit a package
Add `packages/<name>.json` (copy `foxfetch.json`) and open a pull request.
`name`: lowercase, digits, dashes. `commit`: full hash. No dependencies yet.
Updates are a new pull request with a new commit hash.

## Install a package
With [Skulk](https://github.com/pixelvulp/Skulk) installed:
`skulk pkg search` or `skulk pkg get <name>`.

## Maintainer
Settings > Pages > Source: GitHub Actions. Read the code at the pinned commit before merging.
Never merge a submission that changes anything outside `packages/`.
