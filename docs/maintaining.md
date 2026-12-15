# Maintaining the tap

How the cask and the formula get here, and what checks them. Installing is in the [README](../README.md).

## How the cask is updated

[`Casks/abnormal-mail.rb`](../Casks/abnormal-mail.rb) is generated, not written by hand. Each desktop release in [abnormalhq/mail](https://github.com/abnormalhq/mail) uploads the `.dmg` to `downloads.abnormalhq.com`, then `desktop/packaging/release.py` rewrites the cask with the new version and SHA-256, and the release app proposes it here as a pull request (`main` only takes pull requests) with auto-merge, so it lands once its audit passes. Hand edits to the cask are overwritten by the next release, so change the template in `release.py` instead. 0.11.1 was brought in by hand, because that release still pushed straight to `main` and was refused.

Every pull request and every push to `main`, release commits included, runs [`audit.yml`](../.github/workflows/audit.yml) on macOS. After `brew style` and `brew audit --cask --strict --online`, the job installs the app and compares its bundle version with the cask. It checks that the executable named in `Info.plist` supports both Apple Silicon and Intel, then verifies that `brew uninstall --zap` removes the app.

The cask's `livecheck` reads <https://downloads.abnormalhq.com/desktop/latest.json>, so `brew livecheck abnormal-mail` reports the latest published version.

## The `abnormal` formula

The [CLI 1.26.2 tarball](https://downloads.abnormalhq.com/cli/1.26.2/abnormal-1.26.2.tgz) is public. [Pull request #27](https://github.com/abnormalhq/homebrew-tap/pull/27) proposed the first `Formula/abnormal.rb` for that release.

Each `cli-v<version>` release of [abnormalhq/mail](https://github.com/abnormalhq/mail) uploads `abnormal-<version>.tgz` to `https://downloads.abnormalhq.com/cli/<version>/`. The workflow verifies that Homebrew can download it without signing in, then opens a pull request in this tap. The formula becomes available through Homebrew after the pull request merges and the local tap updates. Each release regenerates the formula. Make changes in the release repository's `cli/scripts/formula.mjs`.

The formula's `livecheck` reads the version from [the CLI release manifest](https://downloads.abnormalhq.com/cli/latest.json). Compare the proposed formula's URL and SHA-256 with the manifest for the same version. Each tarball also has a [version-specific checksum](https://downloads.abnormalhq.com/cli/1.26.2/abnormal-1.26.2.tgz.sha256). To verify the archive, set `version` to the release under review and run these commands in an empty directory. Check the printed hash against the formula.

```bash
version=1.26.2
archive="abnormal-${version}.tgz"
curl -fsSLO "https://downloads.abnormalhq.com/cli/${version}/${archive}"
shasum -a 256 "$archive"
```

For revisions that include the formula, [the audit workflow](../.github/workflows/audit.yml) runs the following checks on macOS. The formula test verifies the installed version and checks that an unknown command exits with status 2.

```bash
brew audit --formula --strict --online abnormalhq/tap/abnormal
brew install --formula abnormalhq/tap/abnormal
brew test abnormalhq/tap/abnormal
```
