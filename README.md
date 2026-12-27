# Sneat Homebrew tap

This tap distributes the [Sneat CLI](https://github.com/sneat-co/sneat-cli) for macOS and Linux on Intel and ARM. The generated [cask](Casks/sneat.rb) selects the archive and SHA-256 checksum for your platform.

## Install

```sh
brew tap sneat-co/tap
brew install --cask sneat-co/tap/sneat
brew info --cask sneat-co/tap/sneat
```

Run `sneat` to open the terminal interface. Use `brew upgrade --cask sneat-co/tap/sneat` to upgrade.

## Check a release

Compare the cask version and platform URL with the [upstream releases](https://github.com/sneat-co/sneat-cli/releases). Use `brew fetch --cask sneat-co/tap/sneat` to verify the selected download without installing it. Report mismatches to the CLI maintainers with the version and platform. GoReleaser generates the cask, so correct release metadata upstream.
