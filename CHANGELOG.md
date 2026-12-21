# Release log

## 2.4.0 — 2026-12-21

- Offer recording reminders for supported desktop and browser meetings. Show the recording shortcut and dismiss the reminder after its countdown.
- Add an option to turn off the sound when recording starts.
- Open `.echo` sessions from Finder or the File menu. Sessions outside the workspace appear in History as copies.
- Reduce the Apple Silicon installer by 26.2% compared with 2.3.0.

Source: [800744a](https://github.com/woponi/Echosy/commit/800744a34dece6f620a4b23c6b4d3b95516c1b4f).

Artifact: [Echosy_2.4.0_aarch64.dmg](https://github.com/woponi/echosy-releases/releases/download/v2.4.0/Echosy_2.4.0_aarch64.dmg), 416286564 bytes.

SHA-256: `2a33c84d7b5572d7c831f94ae8eebb945c2567fbe6f13ad3fce57dcb7f10ff7c`.

Validation: 24 Python regression tests, 3 meeting detection tests and the frontend production build passed. The app extracted from the final DMG passed strict signature and Gatekeeper checks. Packaged Qwen and Whisper loaded with no model error and transcribed synthetic speech. The test also verified local AI generation, a 30-minute trial, existing preferences and `.echo` import and History. The packaged document type and artwork matched the purple icons checked in Finder list view.

Apple notarization: Accepted, submission `26fbc33f-29fe-4372-a664-5594bb8ed7a2`. Stapler validation passed. Apple Silicon build.

## 2.3.0 — 2026-11-28

- Improve transcription recovery, filter short noise and filler-only results, and clean AI context.
- Add Claude summaries/chat, transcript search and timestamp citations.
- Show recording titles, recording-path copying and History workspace totals.
- Restore the production trial to 30 minutes.

Source: [3ea08b3](https://github.com/woponi/Echosy/commit/3ea08b3) (release configuration), [eaa5e4b](https://github.com/woponi/Echosy/commit/eaa5e4b74758f1c1157416ce6e9adbb02ba438cf) (packaged application changes).

Artifact: [Echosy_2.3.0_aarch64.dmg](https://github.com/woponi/echosy-releases/releases/download/v2.3.0/Echosy_2.3.0_aarch64.dmg), 564115608 bytes.

SHA-256: `bf1373c8c0d8ea2d9ec85b4bbd5e81080ebeb8461352eb52f4b85aecd4b666de`.

Validation: 24 Python regression tests and frontend production build passed; final DMG app signature verified with `codesign --verify --deep --strict`; packaged VAD asset and 1800-second trial verified; packaged ASR model loaded with no error and generated speech was transcribed; interface and History rendered after relaunch. An initial blank window was observed before relaunch and was not reproduced afterward.

Apple notarization: Accepted, submission `3dd645b6-32ae-4a58-908a-1c57fddaa0ca`. Stapler validation and Gatekeeper assessment passed. Apple Silicon only; existing Intel installer remains unchanged.
