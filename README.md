# upfour Homebrew tap

Homebrew formula for the upfour CLI (`up4`), the command-line client for the
[upfour](https://upfour.io) uptime monitor. The source code is in
[upfour-io/up4](https://github.com/upfour-io/up4).

## Install

```bash
brew install upfour-io/tap/up4
```

## Update

```bash
brew upgrade up4
```

Then restart `up4 listen` wherever it runs as a service: until then the old
version keeps running.

## The formula

`Formula/up4.rb` is generated for every release by `scripts/release.sh` in
[upfour-io/up4](https://github.com/upfour-io/up4) and copied here unchanged.
Do not edit it by hand. Report problems in
[upfour-io/up4](https://github.com/upfour-io/up4/issues).
