# Turtle Lib Helper API

This document describes the shared helper API for **Fabric** and **NeoForge**.

## Loader equivalence

The following classes are provided by the shared `core` module and bundled into both
loader jars, with identical package names on Fabric and NeoForge:

- `net.kroet.turtlelib.UpdateChecker.UpdateChecker`
- `net.kroet.turtlelib.UpdateChecker.UpdateResult`
- `net.kroet.turtlelib.UpdateChecker.UpdatePlatform`
- `net.kroet.turtlelib.UpdateChecker.UpdateReleaseChannel`
- `net.kroet.turtlelib.UpdateChecker.UpdateLoader`
- `net.kroet.turtlelib.UpdateChecker.UpdateRelease`
- `net.kroet.turtlelib.VersionComparator.VersionComparator`

This allows consumer mods (for example PermaClicker) to keep feature logic mostly loader-neutral.

---

## 1) `VersionComparator`

Path:

- `.../src/main/java/net/kroet/turtlelib/VersionComparator/VersionComparator.java`

### Public API

- `int compare(String left, String right)`
- `boolean isGreater(String left, String right)`

### Comparison rules (short version)

1. Numeric segments are compared left/right segment-by-segment (`1.2.10 > 1.2.9`).
2. Release is greater than pre-release (`1.2.0 > 1.2.0-rc1`).
3. Pre-release ranking: `alpha < beta < rc < release`.
4. Numeric suffixes for pre-releases are considered (`beta10 > beta2`).
5. Letter suffixes on main segments are supported (`1.2.0b > 1.2.0a > 1.2.0`).
6. Dot qualifiers are accepted (`1.2.0.rc1`, `1.2.0.beta2`).
7. Pre-release numbers after a separator count too (`2.0.0-beta.2 > 2.0.0-beta.1`).
8. A leading `v` and build metadata after `+` are ignored (`v2.0.0 == 2.0.0+26.3 == 2.0.0`).

### Example (VersionComparator)

```java
boolean update = VersionComparator.isGreater("1.4.0", "1.3.9");
```

---

## 2) `UpdateChecker`

Path:

- `.../src/main/java/net/kroet/turtlelib/UpdateChecker/UpdateChecker.java`

### Purpose (UpdateChecker)

Loader-neutral update check against:

- Modrinth (official API, `api.modrinth.com`)
- CurseForge via CFWidget (`api.cfwidget.com`, an unofficial third-party service that mirrors CurseForge data)

`check(...)` performs **blocking** network requests. Call it from a background thread, never from the game's main thread.

### Constructor

```java
new UpdateChecker(
    userAgent,
    modrinthProjectId,
    curseforgeProjectId,
    UpdateReleaseChannel.BETA,
    minecraftVersion,
    UpdateLoader.FABRIC
)
```

### Parameters

- `userAgent`: identifying HTTP user agent, e.g. `MyMod/1.0.0 (+https://example.com)` (Modrinth requires one).
- `modrinthProjectId`: Modrinth slug or project ID; `null`/blank skips Modrinth.
- `curseforgeProjectId`: **numeric** CurseForge project ID; `null`/blank skips CurseForge. CFWidget slug paths can answer with a cached 404.
- `releaseChannel`: `STABLE` (releases), `BETA` (releases + betas, default for `null`), `ALPHA` (everything).
- `minecraftVersion`: exact Minecraft version a release must support (e.g. `26.3`; use `WorldVersion.name()`).
- `loader`: `UpdateLoader.FABRIC` or `UpdateLoader.NEOFORGE`; only releases for this loader count. `null` disables the loader filter.

### What is queried

- Modrinth: `/v2/project/<id>/version`, filtered by the server with `loaders` and `game_versions`, then by channel.
- CurseForge: `api.cfwidget.com/<id>`; the file list is filtered by file type (channel), loader tag and Minecraft version. The mod version is read from the file name (first `x.y.z`, e.g. `MyMod_2.0.0_MC-26-3_FABRIC_0-19-5.jar`), so keep the file name as the CurseForge display name.
- Each request has a 10-second limit and a 4 MB size cap. A failing platform never prevents the other from being evaluated.

### Result object

`UpdateResult` contains:

- `currentVersion`
- `latestVersion`: the greatest version newer than `currentVersion`, or `null`
- `releases` (`Map<UpdatePlatform, UpdateRelease>`): newest matching release per platform (`version`, `url` of the release page)
- `errors` (`Map<UpdatePlatform, String>`): short reason per platform that failed or had no matching release

Both maps are immutable, contain only queried platforms and never hold `null` values. `hasUpdate()` is `true` when `latestVersion` exists.

### Example (UpdateChecker)

```java
CompletableFuture.runAsync(() -> {
    UpdateResult result = new UpdateChecker(
            "MyMod/1.2.0 (+https://example.com)",
            "my-mod",
            "1234567",
            UpdateReleaseChannel.BETA,
            SharedConstants.getCurrentVersion().name(),
            UpdateLoader.FABRIC)
        .check("1.2.0");
    result.errors().forEach((platform, reason) -> LOGGER.info("{} unavailable: {}", platform, reason));
    if (result.hasUpdate()) {
        UpdateRelease modrinth = result.releases().get(UpdatePlatform.MODRINTH);
        // notify the player on the main thread
    }
});
```

### Privacy

Every request reveals the player's IP address, the user agent (mod name and version), the Minecraft version, the loader and the project ID to the queried service. Consumer mods should document this and offer a switch to disable the check.

---

## Integration in consumer mods (recommended)

1. Keep direct helper usage behind small facades/adapters.
2. Keep version/update logic centralized and reusable.
3. Translate player-facing text with Minecraft's own lang files (`assets/<modid>/lang/*.json`).
4. Isolate loader-specific bootstrap code from helper logic.

This keeps domain logic loader-independent, while only environment wiring differs.
