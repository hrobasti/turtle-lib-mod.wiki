# UpdateChecker 🔔

`UpdateChecker` checks Modrinth and CurseForge (via CFWidget) for a newer release of a mod. Constructor, parameters, result format and an example: [Helper API, section 2](02-‐-Helper-API#2-updatechecker).

## Package

- `net.kroet.turtlelib.UpdateChecker.UpdateChecker`

## Related types

- `UpdateReleaseChannel` (`STABLE`, `BETA`, `ALPHA`)
- `UpdateLoader` (`FABRIC`, `NEOFORGE`)
- `UpdatePlatform` (`MODRINTH`, `CURSEFORGE`)
- `UpdateRelease` (version and release page per platform)
- `UpdateResult`

## Typical flow

1. Run the check on a background thread: `check(...)` blocks for up to about 10 seconds per platform.
2. Pass the mod version as reported by the loader (Fabric `ModContainer` metadata, NeoForge `ModContainer.getModInfo().getVersion()`); `Package.getImplementationVersion()` returns nothing for mod jars.
3. Log `errors()` and show `latestVersion` with the links from `releases()` once the player is in a world.

## Integration guidance

- Keep `UpdateChecker` usage in one dedicated update facade/service in the consumer mod.
- Use the numeric CurseForge project ID.
- Document the queried services and transmitted data for players and offer a switch to disable the check.
- Mod Menu (Fabric) runs its own Modrinth check for installed mods; TurtleLib leaves it enabled.
