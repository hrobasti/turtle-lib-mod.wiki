# Getting Started 🌿

A compact checklist for integrating turtle-lib-mod into mod projects.

## 1) Tooling requirements

- A JDK 17+ to start Gradle. The compile toolchain (the `java` value of the selected matrix target, currently Java 25 for Minecraft `26.3`) is detected automatically or downloaded.
- Source of truth for versions: `config/matrix-targets.json`.
- The repository is a standalone Gradle build: use its own wrapper (`./gradlew`).

## 2) Build and test

From TurtleLib repository root:

- `./gradlew testTurtleLib`

All library code and tests live in the shared core module, so the equivalent direct invocation is:

- `./gradlew :turtlelib-core:test`

Full release build (both loaders plus the loader-neutral core jar) into `dist/`:

- `./gradlew releaseTurtleLib`

Code formatting:

- Java formatting is enforced with Spotless (Eclipse JDT formatter, settings in `config/spotless-eclipse-formatter.properties`). `spotlessCheck` runs with `build`, `testTurtleLib` and `releaseTurtleLib` and fails on unformatted code; `./gradlew spotlessApply` fixes it.
- Null safety is checked with JSpecify: every package is `@NullMarked` (`package-info.java`), and values that may be null are marked `@Nullable`. `nullCheck` runs the Eclipse compiler with the rules in `config/jdt_null_analysis.prefs` (the same ones VS Code uses) on every source set; it runs with `check`, `build` and `testTurtleLib` and fails on any null warning.
- All text files use LF line endings, only `*.bat` uses CRLF (`.gitattributes`, `.editorconfig`).

## 3) Add dependency in consumer mod

Players install TurtleLib as its own mod, so consumer mods only **compile** against it and must not bundle it. Every GitHub release ships a loader-neutral developer artifact for this purpose:

- `TurtleLib_<version>_core.jar` (plus `TurtleLib_<version>_core-source.jar`)

Resolve it from the GitHub release assets with an Ivy repository (Gradle):

```groovy
repositories {
    exclusiveContent {
        forRepository {
            ivy {
                url = uri('https://github.com/hrobasti/turtle-lib-mod/releases/download')
                patternLayout {
                    artifact '[revision]/[artifact]_[revision]_core(-[classifier]).[ext]'
                }
                metadataSources { artifact() }
            }
        }
        filter { includeGroup 'turtlelib' }
    }
}

dependencies {
    api 'turtlelib:TurtleLib:2.0.0'
    // The core jar carries no dependency metadata; declare Gson yourself if you use it directly.
    implementation 'com.google.code.gson:gson:2.10.1'
}
```

- The release tag equals the version (e.g. `2.0.0`); the module name `TurtleLib` must match the asset name exactly (case-sensitive).
- Declare TurtleLib as a required dependency in your mod metadata (`fabric.mod.json` → `depends`, `neoforge.mods.toml` → `[[dependencies.<modid>]]`) with the same minimum version.

## 4) Use helpers through facades (recommended)

For feature mods, keep TurtleLib usage behind small facades in a loader-neutral module:

- update checks via `UpdateChecker`
- version checks via `VersionComparator`

Translate player-facing text with Minecraft's own lang files (`assets/<modid>/lang/*.json` with `Component.translatable`); TurtleLib has no translation system.

## 5) Migrating from 1.x to 2.0

TurtleLib 2.0.0 changes the Java packages and the license:

- Packages moved from `com.github.hrobasti.turtlelib.*` to `net.kroet.turtlelib.*` (class names are unchanged). Update your imports.
- This is **binary-incompatible**: mods compiled against TurtleLib 1.x fail with TurtleLib 2.x and vice versa. Raise your minimum TurtleLib version to `2.0.0` and release your mod together with it.
- License changed from Apache-2.0 to MIT.
- `LangLoader` and `MessageService` were removed; use Minecraft's lang files instead.
- `UpdateChecker` has one constructor with release channel, Minecraft version and loader; see [Helper API, section 2](02-‐-Helper-API#2-updatechecker).
- The mod id `turtlelib` is unchanged.
