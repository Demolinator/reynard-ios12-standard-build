# Reynard iOS 12 build experiment

This is an experimental source transformation and compile test for [Bemly/firefox-ios12](https://github.com/Bemly/firefox-ios12/tree/ad4c82bac6e2bb9c214202a880a3b24133d2a750), based on [Reynard](https://github.com/minh-ton/reynard-browser). It is not an official Mozilla or Reynard release.

The manual workflow checks out the pinned source, applies the changes embedded in the workflow, and requests a sandboxed interpreter-only build. It omits privileged startup calls and the optional startup helper, removes additional development entitlements and hides unavailable update and JIT options. The workflow uses the ordinary archive path without signing credentials.

This experiment does not establish device compatibility. No signing identities, pairing records or personal configuration are required for compilation. The unsigned output requires separate Apple development provisioning before device testing. Do not rely on experimental builds for sensitive accounts.

Changes dated 2026-12-16. See LICENSE for AGPL-3.0 terms. Upstream components retain their own licenses. The complete build recipe and edits are in [.github/workflows/reynard.yml](.github/workflows/reynard.yml).
