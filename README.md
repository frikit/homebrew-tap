# frikit/homebrew-tap

Homebrew formulae for frikit's tools.

| Formula | What |
|---|---|
| [`jvmup`](Formula/jvmup.rb) | reports available updates for sbt, Mill, Maven and Gradle dependencies ([jvm-dependency-updates](https://github.com/frikit/jvm-dependency-updates)) |

## Install

```sh
brew install frikit/tap/jvmup
```

or

```sh
brew tap frikit/tap
brew install jvmup
```

Upgrade with `brew update && brew upgrade jvmup`: Homebrew refreshes taps by
itself only once a day, so `brew upgrade` alone can miss a new release.
macOS and Linux, amd64 and arm64.

## How formulae are updated

The release workflow of each tool generates its formula from the release's
`checksums.txt` and pushes it here, so do not edit `Formula/*.rb` by hand.
This repository's CI installs and tests every formula on macOS and Linux.

## License

Apache License 2.0.
