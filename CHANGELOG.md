# Changelog

All notable changes to the Android WiroKit SDK are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Android-only Kotlin SDK module `ai.wiro:wirokit` (minSdk 26).
- `WiroClient` with API-key, HMAC signature, and proxy authentication.
- Discovery APIs: `searchModels`, `explore`, `getModelSchema`.
- `WiroModel.dynamicPrice` reads `dynamicprice` as JSON text from both
  `Tool/List` and `Tool/Detail`.
- `WiroModel.discount`: the percent that comes off the prices in
  `dynamicPrice`, `approximateCost` and `cps`. `100` means a run is free.
- `WiroTask.chargedCost`: what the wallet paid for the run. It is `null` until
  the charge is booked, a second or two after the run ends, so read the task
  again with `getTask`. It is `0` for a free, failed or cancelled run.
  `totalCost` is unchanged; its docs now say that it is the list price.
- Run / task APIs: `runModel`, `getTask`, `getTaskById`, `cancelTask`,
  `killTask`.
- Uploads: byte arrays and streaming `ContentUri` inputs.
- Coroutine tracking: `watchTask`, `waitForTask`, `subscribe`,
  `subscribeStream` (polling and WebSocket). Both modes end on an equivalent
  terminal `/Task/Detail` snapshot.
- Typed request factories via `object Wiro` (12 models).
- Configurable `WiroClientLimits`, R8 consumer rules, and Kover ≥90%
  SDK-logic coverage gate.
- Jetpack Compose example app with Keystore-backed credentials.
- Dokka HTML documentation, Maven publishing metadata, CI workflow, and
  a clean `consumer-fixture` that resolves the local Maven publication.

### Fixed

- `defaultValue`, `minimum`, `maximum` and `step` of a model parameter carry
  the values the Wiro API sends. They were always `null`.
- The options of a select parameter carry their display label. It was always
  empty.
- `WiroModelSchema.validate` now reports a number outside the limits of its
  parameter. Without the limits, every number passed.
