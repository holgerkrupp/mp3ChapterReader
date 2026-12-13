# mp3ChapterReader: Platform support

**Repository type:** Library package.

The Swift package declares compile-time platform minimums. Availability of an individual symbol can be stricter.

## Build settings observed in source

These are values found in checked-in configurations, not a release matrix. They can differ by target/configuration. Use the actual build settings for the app, extension, package or test under change.

- [Package.swift](../Package.swift): `.macOS(.v13)`, `.iOS(.v16)` (package minimums, not an app-distribution claim).

## Source of truth

- [Package.swift](../Package.swift)
- [README.md](../README.md)

Do not raise or lower minimum versions, add device families, or imply shipping support as part of a documentation-only change. Gate newer APIs by availability when needed and test a fallback on the oldest supported destination. Only mark an integration supported after checking the relevant target and runtime.
