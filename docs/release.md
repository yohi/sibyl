# Release and recovery

The normal release uses release-please with Conventional Commits (no mandatory release labels).
The manifest starts at the existing v3.0.1 tag. Do not manually increment the version.
The common workflows are pinned to 8ece343c49b0520bf7df94fa7af326b9a1d1bddb. Bun remains the dependency manager and test runner; npm is used only for packaging, registry inspection and publication.

On a release, the caller builds/tests and packs once, checks the authenticated registry inventory, publishes the exact artifact, uploads that same artifact, and verifies the registry integrity, channel and downloaded Release Asset SHA-256. An inaccessible registry, a collision or a newer registry version stops publication. The pack job also validates exports and performs npm publish --dry-run on PRs; it does not publish from PRs.

## Recovery boundaries

- Never replace existing tags, releases or package versions.
- For a merged stable release PR still labeled autorelease: pending, an authorized owner may dispatch release-please on master with the current full SHA, version and previously verified tarball SHA-256. The common recovery workflow verifies the pending PR, artifact and registry before mutating anything. A digest mismatch stops recovery.
- The common pending recovery is not a general retry for already tagged release PRs. If the release PR is already tagged and publication or asset upload failed, stop and inspect the saved artifact and registry state. Do not change labels to fabricate a pending PR. A verified tagged-release recovery contract is not provided by the pinned common workflow.
- v3.0.1 is not repaired by this migration. Restore current distribution with the next stable release after owner approval; historical backfill is out of scope.

Registry access requires an authenticated token with package access. A 404 or failed read is not evidence that a package/version is absent.
