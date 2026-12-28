# vixen-packages

## Submit a package
Add `packages/<name>.json` (copy `foxfetch.json`) and open a pull request.
`name`: lowercase, digits, dashes. `commit`: full hash. No dependencies yet.
Updates are a new pull request with a new commit hash.

## Install a package
Clone this repo, clone pixelvulp/vixen inside it, set `VIXEN_HOME` to that folder, then
`vixen vixpkg.vix search` or `vixen vixpkg.vix add <name>`.

## Maintainer
Settings > Pages > Source: GitHub Actions. Read the code at the pinned commit before merging.
Never merge a submission that changes anything outside `packages/`.
