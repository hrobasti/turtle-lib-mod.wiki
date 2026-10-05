# Turtle Lib Helper API

This document describes the shared helper API for **Fabric** and **NeoForge**.

## Loader equivalence

The following classes are provided by the shared `core` module and bundled into both
loader jars, with identical package names on Fabric and NeoForge:

- `com.github.hrobasti.turtlelib.LangLoader.LangLoader`
- `com.github.hrobasti.turtlelib.MessageService.MessageService`
- `com.github.hrobasti.turtlelib.UpdateChecker.UpdateChecker`
- `com.github.hrobasti.turtlelib.UpdateChecker.UpdateResult`
- `com.github.hrobasti.turtlelib.UpdateChecker.UpdatePlatform`
- `com.github.hrobasti.turtlelib.UpdateChecker.UpdateReleaseChannel`
- `com.github.hrobasti.turtlelib.VersionComparator.VersionComparator`

This allows consumer mods (for example PermaClicker) to keep feature logic mostly loader-neutral.

---

## 1) `VersionComparator`

Path:

- `.../src/main/java/com/github/hrobasti/turtlelib/VersionComparator/VersionComparator.java`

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

### Example (VersionComparator)

```java
boolean update = VersionComparator.isGreater("1.4.0", "1.3.9");
```

---

## 2) `UpdateChecker`

Path:

- `.../src/main/java/com/github/hrobasti/turtlelib/UpdateChecker/UpdateChecker.java`

### Purpose (UpdateChecker)

Loader-neutral update check for:

- Modrinth
- CurseForge (CFWidget API)

### Constructors

```java
new UpdateChecker(userAgent, modrinthProjectId, curseforgeProjectId)
```

```java
new UpdateChecker(
    userAgent,
    modrinthProjectId,
    curseforgeProjectId,
    includePrereleases,
    filterByMinecraftVersion,
    minecraftVersion
)
```

```java
new UpdateChecker(
    userAgent,
    modrinthProjectId,
    curseforgeProjectId,
    UpdateReleaseChannel.BETA,
    filterByMinecraftVersion,
    minecraftVersion
)
```

### Parameters

- `userAgent`: HTTP user agent for API requests.
- `modrinthProjectId`: Modrinth slug/project ID.
- `curseforgeProjectId`: CurseForge project ID for CFWidget.
- `includePrereleases`: if `false`, alpha/beta/rc versions are filtered where possible.
- `releaseChannel`: explicit release channel (`STABLE`, `BETA`, `ALPHA`).
- `filterByMinecraftVersion`: if `true`, provider results are filtered by MC version.
- `minecraftVersion`: target MC version (for example `1.21.11`; suffixes like `-forge` are normalized).

### Main method

- `UpdateResult check(String currentVersion)`

Flow:

1. Load latest versions per provider.
2. Compare against `currentVersion` with `VersionComparator`.
3. Return the greatest newer version found as `latestVersion`.

### Result object

`UpdateResult` contains:

- `currentVersion`
- `latestVersion`
- `providerVersions` (`Map<UpdatePlatform, String>`)

And:

- `hasUpdate()` → `true` when `latestVersion` exists.

### Example (UpdateChecker)

```java
UpdateChecker checker = new UpdateChecker(
    "PermaClicker-UpdateChecker",
    "permaclicker-mod",
    "permaclicker-mod",
    UpdateReleaseChannel.BETA,
    true,
    "1.21.11"
);

UpdateResult result = checker.check("1.2.0");
if (result.hasUpdate()) {
    String latest = result.latestVersion();
    // notify user
}
```

---

## 3) `LangLoader`

Path:

- `.../src/main/java/com/github/hrobasti/turtlelib/LangLoader/LangLoader.java`

### Purpose (LangLoader)

Synchronizes and loads locale files as `Properties` from:

- bundled resources (`lang/<locale>.properties`)
- optional data directory (for example `config/<modid>/lang`)

### Expected file names

- Format: `xx_YY.properties` (for example `en_US.properties`, `de_DE.properties`)
- Fallback locale: `en_US`

### Public API (LangLoader)

- `List<String> getBundledLocales(Class<?> resourceAnchor)`
- `List<String> getAvailableLocales(Class<?> resourceAnchor, Path langDir)`
- `void ensureBundledLocales(Class<?> resourceAnchor, Path langDir)`
- `List<String> syncLocale(Class<?> resourceAnchor, Path langDir, String locale)`
- `Properties loadLocale(Class<?> resourceAnchor, Path langDir, String locale)`
- `Properties loadLocaleResource(Class<?> resourceAnchor, String locale)`

### Behavior

- Missing keys from defaults are appended to the target file.
- Locale normalization supports values such as `de-DE` → `de_DE`.
- If no locale is found, `en_US` is used.

### Example (LangLoader)

```java
Path langDir = gameDir.resolve("config").resolve("permaclicker").resolve("lang");

LangLoader.ensureBundledLocales(PermaClicker.class, langDir);
Properties messages = LangLoader.loadLocale(PermaClicker.class, langDir, "de_DE");

String text = messages.getProperty("permaclicker.update.available", "Update available");
```

---

## 4) `MessageService`

Path:

- `.../src/main/java/com/github/hrobasti/turtlelib/MessageService/MessageService.java`

### Purpose (MessageService)

- load and cache locale messages
- resolve prefix placeholders (`<prefix>`, `<prefix_label>`)
- apply replacement placeholders (`<name>` / `{name}`)
- render formatted/plain strings for UI/chat pipelines

### Typical usage

1. Create `MessageService(resourceAnchor, langDir, defaultPrefixRaw, defaultPrefixLabel)`.
2. Call `load("en_US")` (or selected locale).
3. Render with `component(...)`, `format(...)`, `plain(...)`.

### Example (MessageService)

```java
MessageService messages = new MessageService(PermaClicker.class, langDir, "[<prefix_label>]", "PermaClicker");
messages.load("de_DE");

String line = messages.format("permaclicker.update.available", Map.of("version", "1.2.3"));
```

---

## Integration in consumer mods (recommended)

1. Keep direct helper usage behind small facades/adapters.
2. Keep version/update logic centralized and reusable.
3. Keep localization stable via `LangLoader` + `MessageService` with matching key sets.
4. Isolate loader-specific bootstrap code from helper logic.

This keeps domain logic loader-independent, while only environment wiring differs.
