# mp3ChapterReader: Human interface guidance

The library owns parsing, not playback UI; clients distinguish missing metadata from failure and keep reading cancellable.

The host owns navigation, consent and user-visible errors. Do not introduce Apple UI, target dependencies or app entitlements into this module merely to match another repository.

Reference: [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/).

Use the [platform scope](platforms.md) and [validation guide](validation.md) when changing a user-facing flow.
