# Changelog

All notable changes to `@solutionforest/android-health-connect` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Android build failure in host apps on Kotlin 2.5: removed a redundant safe call
  in `AggregateMapper` that the library's warnings-as-errors setting rejected.

## [0.3.19] - 2026-12-01

### Fixed

- Dependabot / transitive security bumps: `minimatch@^10.2.6` → `11.x`
  (`GHSA-g3hv-75wg-m249`, alert #256), `cross-spawn` → `7.1.2` (Windows
  command-injection advisories), and `glob@^13.0.6` → `14.0.6+` (ignore
  pattern amplification).

## [0.3.18] - 2026-11-26

### Added

- React hooks: `useHealthConnectAvailability`, `useHealthConnectPermissions`
  (`[status, request]`), `useReadRecords`, `useMostRecentRecord`, `useAggregate`, and
  `useChanges`. Data hooks share the `{ value, satisfied, loading, error, refresh }`
  shape of `useForegroundPoll`, refetch on app foreground, and drop results after unmount
  or argument changes.
- `example-expo/`: a minimal Expo (SDK 58, dev client) example using the config plugin,
  covering availability, permissions, 7-day steps, and an aggregate.

### Changed

- README: npm version and download badges, "React Native Health Connect" wording,
  a pointer to `@kingstinct/react-native-healthkit` for iOS, and a Support & enterprise
  section. The npm `description` was updated to match.

## [0.3.17] - 2026-11-26

### Changed

- Dev toolchain moved to React Native 0.88 (`@react-native/jest-preset`, builder-bob 0.44),
  ESLint 10 (flat config with explicit plugins), commitlint 21, release-it 21, and
  Gradle wrapper 9.9.2 for the example app. The published library still supports RN ≥ 0.84.
- `abortError` narrows `AbortSignal.reason` to `unknown` for RN 0.88 typings. Runtime behavior is unchanged.
- Docs site: SEO metadata (canonical, Open Graph, Twitter cards, JSON-LD), `sitemap.xml`,
  `robots.txt`, and a new cover and social-share artwork.
- CI: `actions/upload-pages-artifact` v5 and `actions/deploy-pages` v5; Robolectric 4.18.1.

### Fixed

- Docs code highlighter regex now matches the `--!>` comment end (CodeQL `js/bad-tag-filter`).

## [0.3.16] - 2026-11-24

### Added

- `Feature.*` / `FeatureStatus.AVAILABLE` constants for feature gates (no more
  hand-typed `'skinTemperature'` / `'available'`).
- `Availability.*` for HC install status (`AVAILABLE` / `NOT_INSTALLED` /
  `NOT_SUPPORTED`).
- `FhirVersion.R4` (+ `FhirVersion.of(...)`) for PHR `fhirVersion` fields.
- `deleteRecordsByTime` accepts `HealthInstant` / `Date` / ISO string via
  `InstantInput`.

### Changed

- Release CI bootstraps npm 11 from the registry tarball (avoids Actions
  toolcache self-upgrade failures on Node 22.22.2).
- Docs / examples prefer `RecordType.*`, `Feature.*`, and Carbon-style `now()`
  windows over hand-typed strings and absolute ISO samples.

## [0.3.15] - 2026-11-24

### Added

- `RecordType.*` constants (e.g. `RecordType.STEPS`) so write / aggregate /
  changelog callers do not hand-type `'Steps'`-style strings.
- Carbon-style fluent Instant `now()` / `HealthInstant` (`subHours`,
  `subMinutes`, `addDays`, `until`, …) for write sample / `time` fields; pair
  with `timeRangeLastHours` / `timeRangeLastDays` for interval windows.
- Docs site (GitHub Pages): install for **npmjs + GitHub Packages**, getting
  started, API overview, plus an agent skill (`skills.md`) with install steps
  for Cursor, Claude Code, and other agents.

### Changed

- Kotlin bridge: clearer `IllegalArgumentException` messages for unknown
  `recordType` / unmapped record classes (point at `RecordType.*`).

## [0.3.14] - 2026-11-23

### Changed

- Distribution: **npmjs.org is primary** (Trusted Publishing / OIDC from
  `release.yml`); GitHub Packages remains a mirror. Install docs no longer
  require a GitHub Packages `.npmrc`.

## [0.3.13] - 2026-11-23

### Added

- Full Health Connect record parity: `Nutrition`, `Vo2Max`, `Speed`, `Power`,
  `StepsCadence`, `CyclingPedalingCadence`, `WheelchairPushes`,
  `MenstruationFlow`, `MenstruationPeriod`, `OvulationTest`, `CervicalMucus`,
  `IntermenstrualBleeding`, `SexualActivity`, `BasalBodyTemperature`,
  `LeanBodyMass`, `BoneMass`, `BodyWaterMass`, `BasalMetabolicRate`, and
  `HeartRateVariabilityRmssd`, including read/write/delete, changelog
  serialization, typed helpers/permissions, and available aggregate metrics.
- These types are unit-tested but **not fully verified on real devices yet**.

## [0.3.12] - 2026-11-21

### Added

- DX helpers: `ensurePermissions`, `timeRangeToday` / `timeRangeLastDays` /
  `timeRangeLastHours`, `waitForRecords` (poll — HC has no push), `readAllRecords`
  (pageToken drain), `pullChanges` (changelog `hasMore` loop).
- `pollUntil` / `waitUntil` for resume UX (first aggregate often `0` until vendor
  sync finishes); soft timeout keeps last value for the UI.
- `useForegroundPoll` hook and `pollOnForeground` (non-React): poll on mount and
  every `AppState` resume, abort on background, drop stale results; hook exposes
  `{ value, satisfied, loading, error, refresh }` and `enabled` to wait for
  permissions.

## [0.3.11] - 2026-11-21

### Added

- `Permission` constants for typed Health Connect permission strings
  (autocomplete instead of hand-typed literals).
- Quick helpers: `hasPermissions`, `missingPermissions`, `ensureAvailable`
  (optional open store when `notInstalled`).
- `PlannedExerciseSession` CRUD (feature-gated): blocks / steps, completion
  goals, performance targets; `Permission.READ/WRITE_PLANNED_EXERCISE`;
  `readPlannedExerciseSessions`; `ExercisePhase` constants.

### Changed

- CONTRIBUTING: document optional npmjs mirror + require `yarn test:android`.
- Example app: `Permission` constants + “Seed Demo Data (fake)” for QA
  (steps / heart rate / walk — not part of the published API).

### Fixed

- Release workflow fails when git tag `v*` does not match `package.json` version.

## [0.3.10] - 2026-11-21

### Added

- Example app: Health Connect permissions + rationale intent-filters / string;
  recipes for `updateRecords` and background permission.
- README `updateRecords` usage snippet (`metadata.id` required).
- Kotlin tests: segments/laps, zone offsets, `requireMetadataIdForUpdate`,
  `FeatureSupport` name map.

### Fixed

- CI: cache Robolectric `android-all` jars (`~/.cache/robolectric`) and pin Maven
  Central for the test fetcher (avoids flaky `MavenArtifactFetcher` HTTP failures).

## [0.3.9] - 2026-11-20

### Added

- Typed special permissions: `READ_HEALTH_DATA_HISTORY`, `READ_HEALTH_DATA_IN_BACKGROUND`
  (with README / SECURITY guidance and feature-status gating).
- `updateRecords()` for edit/sync; metadata round-trip preserves `id` / recording method /
  optional `device` on write/update.
- `getChanges(token, { pageSize })` soft page-size hint (1–5000).
- Exercise session 1.2 fields (feature-gated): `plannedExerciseSessionId`,
  `rateOfPerceivedExertion` when `exerciseSessionImprovements` is available.
- `ExerciseSegmentType` constants aligned with connect-client 1.2.

### Changed

- `jsonToMetadata` no longer always uses bare `manualEntry()` (supports `*WithId` for updates).
- Expo plugin docs: omitting `permissions` declares none (intent-filters only).
- Example app recipes: aggregates, `getChanges`, history permission, exercise route.

### Fixed

- `ExerciseType` values now match `ExerciseSessionRecord.EXERCISE_TYPE_*` (connect-client 1.2);
  segment-only ids moved to `ExerciseSegmentType`. `WHEEL_CHAIR` kept as alias of `WHEELCHAIR`.

## [0.3.8] - 2026-11-20

### Added

- Aggregate APIs: `aggregateRecord`, `aggregateGroupByDuration` (Instant buckets — avoids
  Android 14+ UTC shift), `aggregateGroupByPeriod` (LocalDateTime calendar buckets).
- Exercise routes on `ExerciseSession`: write `{ route: Location[] }` with optional altitude /
  accuracy (meters); read `{ type: DATA \| NO_DATA \| CONSENT_REQUIRED, route }` with
  `LengthResult` fields; `requestExerciseRoute(recordId)` for one-time consent.
- Permissions: `READ_EXERCISE_ROUTES` / `WRITE_EXERCISE_ROUTE`.
- Changelog APIs: `getChangesToken` / `getChanges` (upsertion + deletion pages,
  `hasMore`, `changesTokenExpired`; tokens valid ~30 days).
- CI `test-android` job + `yarn test:android` for Kotlin / Robolectric unit tests.
- Release workflow: SPDX SBOM on the GitHub Release + Sigstore build/SBOM
  attestations for the packed `.tgz` (GitHub artifact attestations).
- Optional npmjs.org mirror on Release when repo secret `NPM_TOKEN` is set
  (`npm publish --provenance`); GitHub Packages remains the primary registry.

### Changed

- Package metadata aligned with RN library standards: richer `keywords` / description,
  `sideEffects: false`, explicit `exports` for Expo `app.plugin.js` + `react-native`/`import`,
  ship `LICENSE` / `CHANGELOG` / `SECURITY` / logo in the tarball.
- Added PR + feature-request templates; CONTRIBUTING quality-gate checklist;
  SECURITY.md security-model section (HC permissions vs host-app duties).

## [0.3.7] - 2026-11-20

### Added

- `getHealthConnectAvailability()` — detailed status (`sdkStatus`, `provider` framework/apk,
  GMS / Play Store flags, advice) for Android 14+ built-in vs APK install and China / HMS cases.
- Safer `openHealthConnectApp()` using official `market://` Play Store intent with HTTPS
  fallback; Settings fallback when Play Store is missing on Android 14+.

### Fixed

- Clearer `HEALTH_CONNECT_UNAVAILABLE` reject messages (install vs no GMS / China vs unsupported).
- Document that raw `sdkStatus === 3` is `SDK_AVAILABLE` (common misread as “version too old”).

## [0.3.6] - 2026-11-20

### Changed

- Raised static analysis to PHPStan level-10 equivalent for TypeScript:
  max-strict `tsconfig`, type-aware ESLint (`no-explicit-any`, `no-unsafe-*`,
  floating promises, exhaustiveness), and Jest coverage gates
  (statements/lines/functions ≥95%, branches ≥75%).
- Kotlin `allWarningsAsErrors`; safer unit-test assertions (no `!!`).
- CI fails when coverage thresholds drop.

### Fixed

- `checkLibraryUpdate` treats an explicit non-function `fetchImpl` as
  missing fetch (no longer swallowed by `??`).

### Added

- Broader API unit tests (permissions revoke, data-management navigation,
  PHR helpers, default options branches).

## [0.3.5] - 2026-11-20

### Fixed

- Skip applying `kotlin-android` when AGP 9+ already registered the `kotlin` extension (built-in Kotlin). Unconditional apply failed consumer builds with `Cannot add extension with name 'kotlin'`. See [Migrate to built-in Kotlin](https://developer.android.com/build/migrate-to-built-in-kotlin). AGP 8 / `android.builtInKotlin=false` hosts still get the legacy plugin.

### Added

- Contract tests for the AGP 9 Kotlin plugin guard (`src/__tests__/androidAgpKotlinPlugin.test.ts`).

### Changed

- Weekly version-check Action prefers Maven `<latest>` (includes alphas), adds Actions job summary, and documents daily / weekly / bi-weekly cron options.

## [0.3.4] - 2026-11-18

### Added

- Alpha Health Connect API wrappers: mindfulness, skin temperature, activity intensity, matchmaking, and Personal Health Record (PHR) helpers.

## [0.3.3] - 2026-11-18

### Changed

- Packaging / CI alignment for the 0.3.x (AGP 9 / compileSdk 37) line.

## [0.2.4] - 2026-11-18

### Changed

- Stable 0.2.x line (HC `1.1.0`, AGP 8.9 / sdk 36): GitHub Packages + hosted CI parity and security dependency fixes.

[0.3.19]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.19
[0.3.18]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.18
[0.3.17]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.17
[0.3.16]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.16
[0.3.15]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.15
[0.3.14]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.14
[0.3.13]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.13
[0.3.12]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.12
[0.3.11]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.11
[0.3.10]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.10
[0.3.9]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.9
[0.3.8]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.8
[0.3.7]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.7
[0.3.6]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.6
[0.3.5]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.5
[0.3.4]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.4
[0.3.3]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.3.3
[0.2.4]: https://github.com/solutionforest/AndroidHealthConnect/releases/tag/v0.2.4
