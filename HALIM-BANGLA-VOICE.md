# Halim Bangla Voice

A small, Bengali-first Android fork of [VoiceStudio](https://github.com/debpalash/voicestudio)
by debpalash and contributors, focused on on-device Bengali voice cloning.

- App name: **Halim Bangla Voice**, package `com.halim.banglavoice`, version 1.0.0
- Default language: Bengali (bn), English catalog kept as fallback; other locales removed
- Home/tabs trimmed to Speak, Voices (clone), Voice design, Models, Settings
- Model catalogue trimmed to OmniVoice (clone/design) + Whisper tiny/base
  (reference transcription). Models download inside the app on first use.
- arm64-v8a only
- **Telemetry removed**: automatic diagnostics/Supermetry analytics are never
  initialised, no analytics/diagnostics config or destination is bundled,
  consent/analytics/diagnostics toggles and prompts are removed, and content
  reports are disabled (no report client, no default report endpoint).

## Licence / credit

This fork is distributed under the same licence as upstream VoiceStudio:
**AGPL-3.0** (see `LICENSE` and `LICENSE-NOTICE.md`, kept intact). Source for
this modified version is this public repository.

The OmniVoice model downloaded inside the app is **CC-BY-NC** (non-commercial):
do not use generated audio commercially. Whisper model terms are shown in-app
before download.
