# onebid app switch

The onebid.et mobile apps read `onebid-app.json` every time they're opened or brought back on screen. Edit it here on GitHub (pencil icon → Commit changes) and phones pick it up within a minute or two.

`android` and `ios` are separate, so you can switch one off without the other.

| Field | What it does |
|---|---|
| `enabled` | `false` = app is off. People only see `message` and a Try again button. `true` = normal. |
| `message` | Text shown while the app is off (`en` and `am`). |
| `notice` | Banner at the top of the app while it's on. Leave both empty for no banner. |
| `min_build` | Builds lower than this are blocked until the person updates. `0` = nobody blocked. |
| `latest_build` | Builds lower than this get an "update available" prompt they can skip. |
| `update_url` | Where the Update button goes (APK link now, Play Store / App Store link later). |
| `update_message` | Text on the update prompt / update screen. |

Build numbers: Android build = `versionCode` in `android/app/build.gradle.kts`. The app shows its version and build at the bottom of the Profile page.

Keep the commas and quotes as they are. If the file has a mistake in it, the apps ignore it and keep the last good settings, so nothing breaks, but your change won't apply either. A phone that has no internet also keeps its last settings.
