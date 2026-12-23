This project is written in [Blood](https://github.com/anomalyco/blood). Before working on it, read the
Blood skill that ships with the compiler: `~/.blood/default/share/skill/SKILL.md`.

## Invariants

- **Zero back-compat [remove when Blood or this package reaches 1.0.0]:** no deprecations, compatibility
  layers, legacy flags or fallbacks, neither for older Blood versions nor for earlier output of this
  generator. Delete the old path and update callers, tests, the example and the docs in the same commit.
