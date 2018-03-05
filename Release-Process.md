This page describes how to release a new version.

- A release branch is created: eg. `release/2.0.2`.
- Any critical issues should have fixed.
- Readme files updated to aligned with codes on behavior, version.
- CI passed.
- When there are no more additional critical issues, a release tag `2.0.2` is created.
- Code is built from `2.0.2` tag.
- Publish packages to maven staging repository.
- Verify staged packages.
- Promote to maven production repository after verification done.
- Keep this release branch.