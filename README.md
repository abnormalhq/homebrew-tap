# abnormalhq/homebrew-tap

[![Audit](https://github.com/abnormalhq/homebrew-tap/actions/workflows/audit.yml/badge.svg)](https://github.com/abnormalhq/homebrew-tap/actions/workflows/audit.yml)

The [Homebrew](https://brew.sh/) tap for [Abnormal Mail](https://abnormalhq.com/download/), the desktop mail client for Abnormal mailboxes, and for `abnormal`, the command-line client for the Abnormal management API.

| Cask            | App           | Requires                                    |
| --------------- | ------------- | ------------------------------------------- |
| `abnormal-mail` | Abnormal Mail | macOS 11 or later (Apple Silicon and Intel) |

| Formula    | Command    | Requires                                            |
| ---------- | ---------- | --------------------------------------------------- |
| `abnormal` | `abnormal` | macOS or Linux. Homebrew installs Node.js for you.  |

## Install

Check the available cask version, system requirements and download source before installing.

```bash
brew info --cask abnormalhq/tap/abnormal-mail
```

```bash
brew install --cask abnormalhq/tap/abnormal-mail
```

Or tap once and install by name:

```bash
brew tap abnormalhq/tap
brew install --cask abnormal-mail
```

### First launch

Check the installed version with `brew list --cask --versions abnormal-mail`. Substitute that version for `VERSION` in `https://downloads.abnormalhq.com/desktop/VERSION/latest.json` and check the macOS disk image's `signed` field. A signed and notarized release opens normally. Verify the installed app with these commands.

```bash
codesign --verify --deep --strict "/Applications/Abnormal Mail.app"
spctl --assess --type execute --verbose "/Applications/Abnormal Mail.app"
```

If verification fails, leave the app closed. Check the cask's URL and SHA-256 with `brew cat --cask abnormalhq/tap/abnormal-mail` and run `shasum -a 256` on the downloaded disk image. Check that both versions match before comparing hashes. If the hashes differ, contact [support](mailto:support@abnormalhq.com) with the version, macOS release and verification error. Remove personal paths, email addresses and credentials first.

## Update

```bash
brew upgrade --cask abnormal-mail
```

## Uninstall

```bash
brew uninstall --cask abnormal-mail
```

To also delete the app's local data (`~/Library/Application Support/abnormal-mail`):

```bash
brew uninstall --zap --cask abnormal-mail
```

## The `abnormal` command

Check the formula version before installing. The [latest CLI release](https://downloads.abnormalhq.com/cli/latest.json) can appear on the download site while its [formula update](docs/maintaining.md#the-abnormal-formula) is still under review.

```bash
brew tap abnormalhq/tap
brew info --formula abnormalhq/tap/abnormal
```

If the version is missing, run `brew update` and check again after the release pull request merges. Once Homebrew lists the formula, install it and verify the version before signing in.

```bash
brew install --formula abnormalhq/tap/abnormal
abnormal --version
abnormal login        # prompts for an API key
abnormal whoami
abnormal mailboxes list --domain example.com --output table
```

Use `brew test abnormalhq/tap/abnormal` to check the installation without an API key. To update, run `brew upgrade abnormal`. See the [CLI and SDK guide](https://developers.abnormalhq.com/guides/sdks/#the-cli) for options and exit codes.

`abnormal login` saves the key as readable text in an owner-only file under `$XDG_CONFIG_HOME/abnormal` or `~/.config/abnormal`. Keep that file out of support bundles. To remove it, run `abnormal logout` before `brew uninstall abnormal`. Revoke an exposed key in the console even after deleting the file.

## Other platforms

The desktop app is made for the Mac only. On other computers, use [Abnormal Mail in the browser](https://webmail.abnormalhq.com/). See the [desktop client README](https://github.com/abnormalhq/mail/blob/main/desktop/README.md) for features, signing in, and building from source.

## Maintaining

The desktop and CLI release workflows generate the cask and formula. See [Maintaining the tap](docs/maintaining.md) for release and audit details.

## Issues

Report cask or formula packaging problems in [this tap](https://github.com/abnormalhq/homebrew-tap/issues). For mailbox or sign-in problems, contact [support](mailto:support@abnormalhq.com).

## License

[MIT](LICENSE). The license covers this tap's own files; the Abnormal Mail app it installs has its own terms.
