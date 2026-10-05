# LangLoader 📦

`LangLoader` is the locale source of truth in turtle-lib-mod.

## Purpose

- discover bundled locales
- sync locale files into data/config directory
- merge new keys without overwriting existing custom values
- load `Properties` with fallback handling

## Package

- `com.github.hrobasti.turtlelib.LangLoader.LangLoader`

## Key methods

- `getBundledLocales(Class<?> resourceAnchor)`
- `getAvailableLocales(Class<?> resourceAnchor, Path langDir)`
- `syncLocale(Class<?> resourceAnchor, Path langDir, String locale)`
- `loadLocale(Class<?> resourceAnchor, Path langDir, String locale)`

## Notes

- expected format: `xx_YY.properties` (example: `en_US.properties`)
- default fallback locale: `en_US`
- locale tags like `de-DE` are normalized to `de_DE`
