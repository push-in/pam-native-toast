# Changelog

## Unreleased

### Documentation

- README: the PAM Native row of the requirements table says 1.53.1 to < 2.0.0, the range of
  `pam-native.plugin.json`. It said 1.46.6 to < 2.0.0, so a project on an older core read that the
  plugin was compatible and Composer and `pam` refused it (push-in/pam-team#147).

## 0.1.3 - 2026-12-17

- `Toast::message(copyConfirmation: true)` marks a toast that only confirms a clipboard copy. It is skipped on Android 13 and later, where the system shows its own confirmation, and still shown on older Android versions and on iOS.

## 0.1.2 - 2026-11-17

- Android 7.0/7.1 support: the plugin declares minSdk 24 and every newer Android API it uses has a version check and fallback. Requires PAM Native 1.53.1 or later.
