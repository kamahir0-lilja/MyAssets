# Changelog

All notable changes to this package will be documented in this file.

## [0.2.0] - 2026-12-06

- Fix Pipeline 1.0.1 option names and document Unity CLI 1.3 JSON output.
- Limit overlapping CLI searches, cancel stalled searches and clean up on the Editor thread.
- Distinguish existing cache entries from download results and track finalization and rejection.
- Use the Unity 6.6 AssetPackage import API while keeping the earlier Editor fallback.

## [0.1.0] - 2026-11-02

### Added

- Core Editor bridge (`Lilja.MyAssets.Editor`) for diagnosing Unity Asset Store internal services, scanning local `.unitypackage` cache, searching purchased My Assets, managing downloads, and importing packages without requiring `com.unity.pipeline`.
- Optional Unity Pipeline CLI integration (`Lilja.MyAssets.Pipeline.Editor`, enabled via `versionDefines` when `com.unity.pipeline` is present) exposing `myassets_diagnose`, `myassets_cache_list`, `myassets_search`, `myassets_search_status`, `myassets_download`, `myassets_status`, `myassets_abort`, and `myassets_import`.
- Optional Setup menu (`Lilja.MyAssets.Setup.Editor`) to install `com.unity.pipeline` when absent.
