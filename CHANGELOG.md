# Changelog

## 1.3.0

- Only errors make a sound or vibrate. Cleaning, paused, returning, and completion updates are now quiet, using a low-importance Android channel (`Vacuum status`) and `silent` with `push.sound: none` on iOS.
- Errors use a separate high-importance Android channel (`Vacuum alerts`).
- Add a **Notification categories** section with a switch per state (`show_cleaning`, `show_paused`, `show_returning`, `show_error`, `show_completion`) and alert switches (`alert_on_error`, default enabled; `alert_on_completion`, default disabled). All inputs have defaults, so existing automations keep working after a re-import.

## 1.2.0

- Turn the live activity red with an "Error" status when the vacuum enters the `error` state. The vacuum's `error` attribute is appended to the message when available.
- Set explicit blue, red, and green colors on every update so a previous state's color cannot linger after the vacuum recovers.

## 1.1.0

- Keep a "Cleaning complete" live activity after the vacuum docks at the end of a run, instead of dismissing it.
- Add the optional `show_completion` input (default: enabled) to turn the completion message off. Existing automations pick it up without changes.

## 1.0.0 - 2026-11-21

- Initial public release for iOS Live Activities and Android Live Updates.
- Display cleaning, paused, and returning-to-dock states, with optional cleaning progress and battery level.
- Update a single notification per vacuum and phone, then dismiss it when the run ends.
- Provide a stable Home Assistant import URL, in-place re-import instructions, and a tagged version for users who want to pin it.
