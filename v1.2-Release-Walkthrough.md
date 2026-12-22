# v1.2 release walkthrough

The [v1.2 release](https://github.com/Helfernus/MapGenie-Map-Extractor/releases/tag/v1.2) added progress estimates, run logging and GUI controls. [PR #6](https://github.com/Helfernus/MapGenie-Map-Extractor/pull/6) brought the release changes into main.

## What happened

1. Checked Git status, branches, tags and history. Fetched origin and confirmed main contained the latest feature changes.
2. Created `codex/release-v1.2` from main. Compared `v1.1..HEAD` and reviewed the source changes.
3. Updated `APP_VERSION` to 1.2, added the v1.2 and v1.1 changelog entries to README, and updated the release instructions.
4. Created a Python 3.14 build environment, installed development dependencies and PyInstaller, and saved the installed versions with `pip freeze`.
5. Ran the test suite with coverage. Windows ran 119 tests with 2 skips and 95% coverage.
6. Checked live discovery for GTA III and RDR2. Built separate onedir CLI and GUI applications with PyInstaller and bundled curl_cffi.
7. Verified the frozen CLI version and help, live discovery, a small GTA III extraction and cache reuse. The GUI launched. Full GUI interaction and clean-machine checks were not completed.
8. Staged the GUI and CLI folders, README, tile reference, release instructions and build requirements. Created the Windows ZIP and SHA-256 file. Extracted the ZIP and checked its contents and CLI version.
9. Committed the source and checksum, tagged the release commit `v1.2`, and pushed the branch and tag.
10. Uploaded the ZIP and checksum to a draft GitHub release, verified the assets and published it. Downloaded the published ZIP and verified its SHA-256 against the local ZIP.
11. Opened PR #6 to bring the release commit into main.

## Improvement for future releases

For v1.2, the tag and release were published before the PR was merged. The [release guide](Release-Guide) places PR review and merge before the final build, tag and publication. Build from the recorded merged commit, then tag that same commit. This keeps source, binaries and the default branch aligned.

The existing v1.2 tag should remain unchanged. If its PR was merged using a merge commit, the tagged commit remains in main's history. A squash or rebase merge can produce a different commit ID even when the files match.
