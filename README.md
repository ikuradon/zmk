# ikuradon/zmk

Fork of [zmkfirmware/zmk](https://github.com/zmkfirmware/zmk) that carries
[sekigon-gonnoc/zmk](https://github.com/sekigon-gonnoc/zmk) `v0.4+nemu-link`
rebased onto the official `main`, for
[ikuradon/zmk-config-torabo-tsuki-lp](https://github.com/ikuradon/zmk-config-torabo-tsuki-lp).

This `automation` branch is the default branch only so that the scheduled
workflow runs. The firmware source is on these branches:

- `nemu-link`: the latest rebase whose zmk-config build passed. zmk-config's `west.yml` points here.
- `nemu-link-candidate`: the latest rebase attempt, before it is built.
- `nemu-link-YYYYMMDD` tags: every published `nemu-link`, so the ZMK source of an older build
  can be checked out again.
- `main`: an untouched mirror of the upstream default branch at fork time.

## Track nemu-link workflow

[`.github/workflows/track-nemu-link.yml`](.github/workflows/track-nemu-link.yml)
runs every Monday 03:00 JST (and on demand):

1. Rebase the latest `sekigon-gonnoc/zmk` `v0.4+nemu-link` onto `zmkfirmware/zmk` `main`; stop if nothing changed since the last publish.
2. Push the result to `nemu-link-candidate`.
3. Build every firmware of zmk-config with the candidate (zmk-config's reusable `build-firmware.yml`).
4. All builds green: move `nemu-link` to the candidate and add a dated tag.

A conflict or a failed build opens an issue labelled `nemu-link-tracking`
(or comments on the open one) and fails the run; `nemu-link` stays as it was.

## What a tag pins

A tag pins only this repository's ZMK source. It does not pin the zmk-config commit,
the other west projects that follow a branch (for example `zmk-feature-status-led@main`),
or the `zmkfirmware/zmk-build-arm:stable` container, so rebuilding from a tag can give a
different firmware.
