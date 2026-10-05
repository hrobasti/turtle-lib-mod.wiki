# VersionComparator 🔍

`VersionComparator` is the canonical version ordering helper in turtle-lib-mod.

## Package

- `com.github.hrobasti.turtlelib.VersionComparator.VersionComparator`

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

## Recommended usage

Use `VersionComparator` as the single source of truth for all version decisions in feature mods and update flows.
