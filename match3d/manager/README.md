# Match3D manager update channel

This path is reserved for `channel.json`, the owner-signed manifest checked by future public Match3D Manager builds. It tracks the manager independently of other releases in this repository.

Publish a complete, verified tools-only ZIP as a versioned GitHub Release asset. Sign its version, exact download URL, byte size and SHA-256 with the existing owner tool, then commit the signed manifest as `match3d/manager/channel.json` on `main`. During migration, publish that manifest on the existing feed as well so installations on older builds can see it.

Use this channel for published manager builds. Unreleased mods and tester-only builds stay outside the public update channel.
