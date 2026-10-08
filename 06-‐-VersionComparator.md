# VersionComparator 🔍

`VersionComparator` is the canonical version ordering helper in turtle-lib-mod.

## Package

- `net.kroet.turtlelib.VersionComparator.VersionComparator`

## Purpose

- compare semantic-style version strings safely
- handle pre-release tags (alpha/beta/rc)
- provide deterministic ordering for update prompts and guardrails

## Main API

- `compare(String left, String right)`
- `isGreater(String left, String right)`

## Practical rules

- numeric segments are compared segment-by-segment
- release is newer than pre-release
- prerelease rank: `alpha < beta < rc < release`
- pre-release numbers count, also after a separator (`beta.2 > beta.1`)
- a leading `v` and build metadata after `+` are ignored

## Recommended usage

Use `VersionComparator` as the single source of truth for all version decisions in feature mods and update flows.
