# testing

The Veilborn needs more than one kind of test. build checks, resource validation, game loading and visual inspection prove different things.

## test layers

| layer | what it can establish | what it cannot establish alone |
|---|---|---|
| JSON parsing | files contain parseable JSON | that Minecraft accepts every schema field |
| `validateWorldgen` | selected resource references and structural rules are consistent | that all runtime codecs and generation behavior are correct |
| Gradle build | the configured project tasks complete | that the mod behaves correctly in-game |
| Minecraft launch | the mod and resources load in that instance | that distant terrain and every biome behave correctly |
| in-game exploration | observed behavior for the tested seed and locations | universal correctness across all seeds and regions |

## before testing

- check `git status` and record the commit being tested.
- build from the current source.
- use a Fabric instance for Minecraft 26.3.
- back up any world that matters.
- use a disposable test world for world-generation experiments.
- record the seed and coordinates.

## build checks

for world-generation data:

```powershell
.\gradlew.bat validateWorldgen
```

for the full configured build:

```powershell
.\gradlew.bat build
```

for a clean rebuild when generated output may be stale:

```powershell
.\gradlew.bat clean
.\gradlew.bat build
```

## in-game dimension test

the current prototype instructions are in `DEVELOPMENT.md`. use its temporary dimension-entry command and return command. do not mistake those developer commands for a finished player-facing progression system.

test at more than one location and height. inspect terrain shape, biome selection and surface material as separate observations.

## world-generation test matrix

for a meaningful terrain change, consider recording:

| test dimension | what to record |
|---|---|
| seed | exact world seed |
| location | x, y, z |
| terrain | island size, spacing, continuity and vertical placement |
| biome | displayed biome identifier |
| surface | top block and visible material transitions |
| stability | whether the result repeats in another region or seed |

not every change needs a huge test campaign. match the test effort to the risk of the change.

## regression testing

when a change fixes one location, inspect nearby and distant regions for regressions. when changing shared noise or density functions, test multiple regions and more than one seed where practical.

## reporting a test

a test report should say exactly what ran and what happened. use words like:

- **passed** — the named check completed successfully.
- **failed** — the named check returned a failure.
- **not tested** — no result is available.
- **observed** — a behavior was seen in a specific test setup.

avoid saying "works" without explaining what was tested.
