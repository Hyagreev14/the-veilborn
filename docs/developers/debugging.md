# debugging

debugging should turn an observation into a testable explanation. avoid changing several unrelated settings and hoping the problem disappears.

## capture the failure first

before editing anything, record:

- the exact command or action that caused the issue.
- the full error message, not only the final line.
- the Minecraft version and Fabric instance used.
- the Java version.
- the current Git commit.
- the relevant log or Gradle output.
- whether the issue happens every time or only in one world or seed.

remove secrets and personal information before sharing logs publicly.

## identify the failing layer

| symptom | first area to inspect |
|---|---|
| Gradle cannot configure the project | Java, Gradle Wrapper, plugin repositories and build files |
| compilation fails | Java source and compiler output |
| resource validator fails | JSON syntax and the exact reference named by the task |
| game fails while loading resources | Minecraft resource codecs, identifiers and game log |
| dimension cannot be resolved | dimension identifier and registration/data resources |
| dimension loads with wrong terrain | noise settings, density functions and vertical bounds |
| wrong biome appears | climate noise and multi-noise parameter ranges |
| wrong surface block appears | surface rule conditions and ordering, plus terrain context |
| game runs but a planned feature is absent | verify whether the feature is implemented and connected at all |

this table is a starting point, not a diagnosis. use the evidence from the actual failure.

## world-generation debugging

for terrain problems, preserve a reproducible test:

1. record the world seed.
2. record the coordinates and approximate height.
3. record the dimension and biome.
4. describe the terrain shape and surface material separately.
5. capture screenshots if they help show scale or distribution.
6. compare the result with the previous build using the same seed where practical.

for a density problem, trace the final density expression back through every input. identify which term determines the broad shape and which terms add variation. inspect the vertical constraints and whether they leave a large region continuously positive.

for a material problem, inspect the surface rule tree and determine which condition matches the location. do not infer the cause from the block appearance alone.

## one-variable experiments

change one logical variable per test. record the old value, new value, expected effect and actual effect. if the result does not match the prediction, keep that information; it helps eliminate incorrect explanations.

## preserve useful evidence

keep small notes in the relevant issue, commit or development log. a useful record looks like:

```text
test:
commit:
seed:
coordinates:
change:
expected:
observed:
result:
next question:
```

## avoid debugging traps

- do not call a successful build proof of correct in-game behavior.
- do not change versions before identifying a compatibility error.
- do not delete logs before capturing the relevant failure.
- do not edit generated build output instead of source files.
- do not assume a planned feature exists.
- do not stack multiple speculative changes into one test.
