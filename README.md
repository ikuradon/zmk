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

1. Rebase the latest `sekigon-gonnoc/zmk` `v0.4+nemu-link` onto `zmkfirmware/zmk` `main`.
2. Apply the [patches](#patches) on top; stop if nothing changed since the last publish.
3. Push the result to `nemu-link-candidate`.
4. Build every firmware of zmk-config with the candidate (zmk-config's reusable `build-firmware.yml`).
5. All builds green: move `nemu-link` to the candidate and add a dated tag.

A conflict, a patch that does not apply or a failed build opens an issue labelled
`nemu-link-tracking` (or comments on the open one) and fails the run; `nemu-link`
stays as it was.

## Patches

[`patches/`](patches) holds this fork's own fixes, as `git format-patch` files. Because
`nemu-link` is rebuilt from upstream every week, a commit pushed only to `nemu-link`
would be lost; put it here instead. After the rebase the workflow applies every
`patches/*.patch` in name order with `git am --3way`.

- A patch that no longer applies fails the run and opens the issue. Redo the rebase by
  hand, fix the patch on top of it and regenerate the file, or delete it.
- A patch already in the source (it applies in reverse, or `git am` finds nothing to
  change) is skipped; the run still publishes, and the issue asks to delete the file.
  The issue gets a comment on every run until the file is deleted.

To add one, commit the fix on top of `nemu-link`, then run
`git format-patch -1 --zero-commit --no-signature --start-number=<next> -o patches/`
(`<next>` is one more than the highest number in `patches/`, so name order is the
order added) and commit the file here.

| Patch | Why | Drop when |
| --- | --- | --- |
| `0001-fix-behaviors-validate-keyboard-usages-against-the-report-max.patch` | Studio refuses keyboard usages above 0x67 (LANG1/LANG2, INTERNATIONAL1-9, F13-F24) on the HKRO report; upstream bounds them by the NKRO report max. | `app/src/behavior.c` `validate_hid_usage()` uses `ZMK_HID_KEYBOARD_MAX_USAGE` upstream. |
