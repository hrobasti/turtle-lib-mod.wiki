A compact checklist for integrating turtle-lib-mod into mod projects.

## 1) Tooling requirements

- JDK depends on target Minecraft/matrix (`java_language_version`)
- current mapping: Java 21 for `1.21.x`, Java 25 for `26.1`
- source of truth: `config/matrix-targets.json` (`java` field)

## 2) Build and test

From TurtleLib repository root:

- `fabric/gradlew test`
- `neoforge/gradlew test`

Optional (if you are in a monorepo workspace with root orchestration):

- `./gradlew -p mods/turtle-lib-mod/fabric test`
- `./gradlew -p mods/turtle-lib-mod/neoforge test`

## 3) Add dependency in consumer mod

Ensure your consumer mod includes turtle-lib-mod on the compile/runtime classpath.

## 4) Use helpers through facades (recommended)

For feature mods, keep turtle-lib usage behind facades:

- locale via `LangLoader`
- message rendering via `MessageService`
- update checks via `UpdateChecker`
- version checks via `VersionComparator`

## 5) Keep locale files consistent

Bundle locale files as:

- `lang/en_US.properties`
- `lang/de_DE.properties`

`LangLoader` handles normalization and fallback behavior.
