# Homebrew Sotto

Homebrew tap for [Sotto](https://github.com/jokeuncle/sotto), a quiet desktop aphorism companion for macOS.

## Install

```sh
brew tap jokeuncle/sotto
brew install --cask sotto
```

Or install directly:

```sh
brew install --cask jokeuncle/sotto/sotto
```

## First Launch

The cask clears quarantine automatically after install. If macOS still says Sotto is damaged, cannot be opened, or blocks the first launch, run:

```sh
xattr -dr com.apple.quarantine /Applications/Sotto.app
open /Applications/Sotto.app
```

Only run this for a Sotto release you trust.

## Brewfile

```ruby
tap "jokeuncle/sotto"
cask "sotto"
```
