# UpdateChecker 🔔

`UpdateChecker` performs provider-based release checks for mod updates.

## Package

- `com.github.hrobasti.turtlelib.UpdateChecker.UpdateChecker`

## Purpose

- query Modrinth and CurseForge project metadata
- apply release-channel filtering (`STABLE`, `BETA`, `ALPHA`)
- optionally filter by Minecraft version
- return aggregated provider results

## Related types

- `UpdateReleaseChannel`
- `UpdatePlatform`
- `UpdateResult`

## Typical flow

1. create checker with project IDs + channel + MC version filter settings
2. call `check(currentVersion)`
3. compare `latestVersion` against local version (usually via `VersionComparator`)

## Integration guidance

In consumer mods, keep `UpdateChecker` usage in one dedicated update facade/service. This avoids provider logic leaking into UI and gameplay code.
