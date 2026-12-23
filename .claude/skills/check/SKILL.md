---
name: check
description: Build and test WeatherApp the way CI does — runs unit tests, Android Lint and a debug build, with this project's known gotchas handled. Use to verify a change compiles and passes before pushing.
---

Run the project's verification the way CI does, then report results plainly.

## Steps

1. **Preflight — untracked config.** Both files are gitignored and the build fails without them. If one is missing, stop and tell the user:
   - `secrets.properties` at the repo root: copy `local.defaults.properties` and fill in `API_KEY` (OpenWeatherMap) and `PLACES_API_KEY` (Google Places).
   - `app/google-services.json`: the Firebase config. There is no template for it.

   In a git worktree, copy both from the main checkout instead.

2. **Unit tests** (CI runs this):
   ```
   ./gradlew testDebugUnitTest
   ```
   For a single test, narrow with `--tests "com.gago.weatherapp.SomeTest"`.

3. **Android Lint** (CI runs this too):
   ```
   ./gradlew lintDebug
   ```
   It checks against `app/lint-baseline.xml`. Fix new findings; if the baseline itself is outdated, regenerate it, never hand-edit it.

4. **Debug build** (not a CI step, but it catches packaging and stability problems):
   ```
   ./gradlew assembleDebug
   ```
   If the stability-analyzer tasks (`debugStabilityCheck`) are the only thing failing and you just need to confirm compilation, rerun with `-x debugStabilityCheck -x releaseStabilityCheck`, and surface the stability warnings to the user rather than silently skipping them.

5. **Report:** state pass/fail for each step with the relevant output. If tests failed, quote the failing test names and assertion messages. Do not claim success unless all three steps actually passed.

## Notes

- **Passing here does not mean CodeQL will pass.** CodeQL only runs on `main` and on PRs to `main`, and it fails if `kotlin` in `gradle/libs.versions.toml` is newer than it supports. If the change bumps `kotlin`, check the new version against the [supported versions](https://codeql.github.com/docs/codeql-overview/supported-languages-and-frameworks/) and report the result. See the Kotlin gotcha in `CLAUDE.md`.
- Instrumented tests (`connectedAndroidTest`) need a device/emulator and are out of scope here unless the user asks.
- This is additive to the bundled `/verify` skill; use `/verify` when you need to actually run the app and observe behavior.
