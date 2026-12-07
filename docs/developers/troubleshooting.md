# troubleshooting

this page is a first stop for common development problems. it is not a complete list of every possible Minecraft, Fabric or Gradle failure.

## Gradle cannot start

check:

```powershell
java -version
.\gradlew.bat --version
```

the project targets Java 25. verify that the active JDK and Gradle Wrapper are the expected versions. check the full error before changing environment variables or project configuration.

## first build takes a long time

the Gradle Wrapper may need to download its distribution and dependencies on the first run. check whether download or configuration output is still progressing. a slow first build is not automatically a broken build.

## dependency or plugin resolution fails

inspect the exact artifact and repository named in the error. check network access and the configured repositories in `settings.gradle`. do not randomly replace Fabric Loom, Loader or Minecraft versions.

## worldgen validation fails

run the validator directly:

```powershell
.\gradlew.bat validateWorldgen
```

read the first meaningful failure message. it may identify invalid JSON, a missing referenced resource, an unexpected climate range or a mismatch between biome files and biome-source entries.

fix the source resource. do not edit generated output to silence the validator.

## validator passes but Minecraft fails to load

the project validator checks selected structural relationships. it is not a complete Minecraft codec validator. capture the game log and inspect the exact resource or codec named by Minecraft.

check resource identifiers, file locations, JSON field names and target-version schema. compare against documentation for Minecraft 26.3 rather than an older release.

## dimension cannot be entered

check that the dimension identifier is exactly `veilborn:the_veilborn` and that the dimension resource is included in the built JAR. inspect the game log for resource loading or registry errors. confirm that the test instance is using the JAR you just built.

## terrain is one huge mass or has the wrong shape

do not immediately add more noise files. inspect the final density expression, its inputs, vertical constraints and surface rules. separate the question "where is terrain solid?" from "which block covers the surface?".

record seed, coordinates and the observed shape. change one logical input at a time and compare against a previous test.

## wrong surface block

inspect the configured surface rule conditions and their order. determine which rule matches the tested location. also confirm that the biome and terrain context are what you expect.

## wrong biome

inspect the biome-source entry and climate parameter ranges, then inspect the climate noise inputs. a biome JSON file can be valid while its biome is difficult or impossible to select because of the source configuration.

## when the page does not solve it

capture the full error, current commit, versions, reproduction steps and relevant files. then add a concise note to the relevant issue or development record so the same investigation does not need to start from zero next time.
