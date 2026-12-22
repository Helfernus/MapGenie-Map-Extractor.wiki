# Release guide

This guide covers a portable Windows x64 release of MapGenie Map Extractor. Commands use PowerShell from the repository root. Replace the example version with the intended version throughout.

## 1. Synchronize and branch

Check for local changes before switching branches. Preserve any work in progress.

```powershell
git status --short --branch
git fetch origin --tags
git switch main
git pull --ff-only origin main
git tag --sort=-version:refname
git switch -c codex/release-v1.3
```

If the branch or tag already exists, inspect it before choosing a name. The example version is illustrative.

## 2. Review changes and update documentation

Compare the previous release tag with the branch. For example, when preparing the release after v1.2.

```powershell
git log v1.2..HEAD --oneline --no-merges
git diff v1.2..HEAD --stat
git diff v1.2..HEAD
```

Update `APP_VERSION` in `map_extractor.py`, add a changelog entry in `README.md`, and update the release guide if the process changed. Describe user-visible features, fixes, and relevant limitations. Keep earlier changelog entries and release assets.

## 3. Prepare an isolated environment and test

The project supports Python 3.11+. The v1.2 Windows package used Python 3.14 and PyInstaller.

```powershell
py -3.14 -m venv .venv-build
.\.venv-build\Scripts\python.exe -m pip install -r requirements-dev.txt pyinstaller
.\.venv-build\Scripts\python.exe -m coverage run -m unittest discover -s tests
.\.venv-build\Scripts\python.exe -m coverage report -m --fail-under=90
.\.venv-build\Scripts\python.exe map_extractor.py --version
.\.venv-build\Scripts\python.exe -m pip freeze | Set-Content -Encoding utf8 build-requirements.txt
```

Stop if tests fail. CI also tests Windows and Ubuntu with Python 3.11 and 3.14. Save the dependency list with the package for reproducibility.

## 4. Check live discovery

```powershell
.\.venv-build\Scripts\python.exe map_extractor.py "https://mapgenie.io/grand-theft-auto-3/maps/liberty-city" --inspect --transport auto --tls-status
.\.venv-build\Scripts\python.exe map_extractor.py "https://mapgenie.io/grand-theft-auto-3/maps/liberty-city" --inspect --transport chrome
.\.venv-build\Scripts\python.exe map_extractor.py "https://rdr2map.com/" --inspect --transport chrome
```

Check layers, bounds and available zoom levels. Run a small extraction and repeat it to verify cache reuse. Live availability can change. Check a corporate network and clean Windows machine when available. Review logs for local paths and URLs before sharing.

## 5. Review and merge the release PR

```powershell
git add README.md map_extractor.py First-Release-Instructions.md
git diff --cached --check
git commit -m "Prepare MapGenie Map Extractor v1.3 release"
git push -u origin codex/release-v1.3
```

Stage any other intended source or documentation changes explicitly. Open a PR targeting `main`. Include a summary, test results, live checks, and known limitations. Review the diff and wait for CI. Merge the PR before creating the final tag.

## 6. Build from the merged commit

Update local `main` and record the commit. Verify it contains the intended version and changes.

```powershell
git switch main
git pull --ff-only origin main
git status --short --branch
git log -1 --oneline
```

Build in the isolated environment from this commit. Re-run tests if the merge changed the source.

```powershell
.\.venv-build\Scripts\python.exe -m PyInstaller --noconfirm --clean --onedir --console --name MapExtractorCLI --hidden-import=_cffi_backend --collect-all curl_cffi map_extractor.py
.\.venv-build\Scripts\python.exe -m PyInstaller --noconfirm --clean --onedir --windowed --name MapExtractor --hidden-import=_cffi_backend --collect-all curl_cffi gui.py
```

The CLI and GUI folders each contain an executable and an `_internal` directory. Keep each folder intact.

## 7. Validate the packaged applications

```powershell
.\dist\MapExtractorCLI\MapExtractorCLI.exe --version
.\dist\MapExtractorCLI\MapExtractorCLI.exe --help
.\dist\MapExtractorCLI\MapExtractorCLI.exe "https://mapgenie.io/grand-theft-auto-3/maps/liberty-city" --inspect --transport chrome
.\dist\MapExtractorCLI\MapExtractorCLI.exe "https://rdr2map.com/" --inspect --transport chrome
.\dist\MapExtractor\MapExtractor.exe
```

Check GUI startup, Analyze, progress, Stop, Reset and folder actions. Run a small extraction at a supported zoom and confirm the PNG, manifest and cached rerun. Test on a clean Windows machine when possible. Record checks that could not be completed.

## 8. Stage the archive and checksum

Use a new version directory. The following example refuses to overwrite an existing archive or staging directory.

```powershell
$releaseName = "MapGenie-Map-Extractor-v1.3-Windows-x64"
$stage = Join-Path (Get-Location) "release/$releaseName"
$zip = "$stage.zip"
if ((Test-Path -LiteralPath $stage) -or (Test-Path -LiteralPath $zip) -or (Test-Path -LiteralPath "$zip.sha256")) {
    throw "Release destination already exists"
}
New-Item -ItemType Directory -Path $stage | Out-Null
Copy-Item -LiteralPath dist/MapExtractor -Destination (Join-Path $stage GUI) -Recurse
Copy-Item -LiteralPath dist/MapExtractorCLI -Destination (Join-Path $stage CLI) -Recurse
Copy-Item -LiteralPath README.md,TILESET_REFERENCE.md,First-Release-Instructions.md,build-requirements.txt -Destination $stage
Compress-Archive -LiteralPath $stage -DestinationPath $zip
$hash = (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash.ToLowerInvariant()
"$hash  $releaseName.zip" | Set-Content -Encoding ascii -LiteralPath "$zip.sha256"
```

Extract the ZIP into a fresh directory and verify the checksum and CLI version. Commit the checksum if tracking checksums in the repository. Keep the ZIP as a release asset.

## 9. Tag and publish

Tag the exact merged commit used to build the package. If another commit landed on `main` during the build, use the recorded commit ID.

```powershell
git tag -a v1.3 <verified-commit-id> -m "MapGenie Map Extractor v1.3"
git push origin v1.3
```

Create a GitHub draft release for the tag. Add the ZIP and matching checksum. Include highlights, download instructions, verification results and a link to the previous-tag comparison. Verify assets before publishing. Never move a published tag to different code.

## 10. Verify the public release

Download the published ZIP and checksum. Compare the downloaded SHA-256 with the checksum and the local build. Extract the archive and check the CLI version and GUI startup. Confirm the release points to the intended tag and commit.

## Final checklist

- [ ] Version and changelog reviewed
- [ ] Automated tests and CI passed
- [ ] Live and packaged checks recorded
- [ ] Release PR merged
- [ ] Package built from the tagged commit
- [ ] ZIP and checksum verified
- [ ] Release published and downloaded assets verified
