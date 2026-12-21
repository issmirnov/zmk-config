# ZMK Config

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/issmirnov/zmk-config)

Use https://nickcoutsos.github.io/keymap-editor/ to edit.

See [Actions output](https://github.com/issmirnov/zmk-config/actions) for firmware downloads.

## ZMK Version

This config builds SethMilliken's [`zen-display-patches`](https://github.com/SethMilliken/zmk/tree/zen-display-patches) branch: ZMK main (Zephyr 4.1, LVGL 9) plus e-ink display tweaks for the Corne-ish Zen (periodic full refresh, alternative IL0323 refresh, logo choice, layer widget tweaks). The display options are set in `config/corneish_zen.conf`. See [caksoylar's gist](https://gist.github.com/caksoylar/c411313990978e1903c244f03039187a) for background.

`config/west.yml` follows the branch, so every build picks up its current head.

### Local ZMK patches

CI applies every `patches/zmk/*.patch` to the ZMK checkout after `west update` and before building.

- `0001-corneish-zen-show-active-ble-profile.patch`: the Zen's Bluetooth icon kept the old profile number after switching profiles. Since ZMK [#3140](https://github.com/zmkfirmware/zmk/pull/3140) the keyboard reports "no output" until the new profile connects, and the Zen widget ignored that state. The patch makes the icon always show the active profile: filled badge when connected, hollow badge when paired but not connected, radio waves when the slot is empty and ready to pair. Upstream tracks the same bug for the generic widget in [#3517](https://github.com/zmkfirmware/zmk/issues/3517).

If a build fails with "ZMK patch no longer applies", the fork changed under the patch. Delete the patch if upstream fixed the bug; otherwise refresh it.

## Rendered Keymap

(using https://github.com/caksoylar/keymap-drawer)

![layout](keymap-drawer/corneish_zen.svg)
