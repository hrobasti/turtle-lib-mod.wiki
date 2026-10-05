# MessageService 💬

`MessageService` provides localized output rendering on top of `LangLoader`.

## Purpose

- load and cache locale messages
- apply prefix placeholders (`<prefix>`, `<prefix_label>`)
- inject replacement placeholders
- render as component-style string or plain text

## Package

- `com.github.hrobasti.turtlelib.MessageService.MessageService`

## Typical usage

1. create `MessageService(resourceAnchor, langDir, defaultPrefixRaw, defaultPrefixLabel)`
2. call `load("en_US")` (or selected locale)
3. render with `component(...)`, `format(...)`, `plain(...)`

## Integration note

For consumer mods, route direct usage through a dedicated facade layer to keep feature code decoupled from helper internals.
