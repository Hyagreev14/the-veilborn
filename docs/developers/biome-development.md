# biome development

this page explains how to work on the biome resources used by The Veilborn.

## what a biome controls

a biome definition describes biome-level properties and effects. depending on its configured fields and Minecraft's resource schema, it can influence aspects such as atmosphere, environmental behavior, sounds, particles, effects and configured generation features.

a biome definition does not, by itself, decide the complete terrain shape. terrain density belongs to the dimension's noise-generation configuration. biome placement belongs to the biome source and its climate parameters.

keep these responsibilities separate when diagnosing a problem.

## current biome selection

the current dimension prototype uses a multi-noise biome source. each biome entry in the dimension's biome source has climate parameters used by Minecraft to match sampled climate values.

the project currently documents ten custom biome definitions. check the actual biome-source entries and files before relying on that count after future edits.

## adding a biome: checklist

1. decide what role the biome has in the dimension.
2. choose a stable lowercase snake_case resource name.
3. create the biome JSON in the correct namespace and resource directory.
4. add a matching biome-source entry with the required climate parameters.
5. check that the resource identifier matches the filename.
6. run `.\gradlew.bat validateWorldgen`.
7. run the full build.
8. test the biome distribution in a new test world or a region that has not already been generated.
9. record the seed, coordinates and observed result.

do not assume a biome is implemented just because its JSON exists. it must also be reachable through the biome source and its intended content must be configured.

## climate ranges

when changing climate parameter ranges, consider the neighboring entries as well as the target biome. overlapping ranges may be intentional, but broad or poorly separated ranges can make distribution difficult to reason about.

keep ranges valid and ordered. the project validator checks that selected climate fields contain two numeric values in ascending order. this does not prove the distribution is balanced or that the game accepts every possible resource combination.

## features and carvers

the current prototype documentation notes that the Open Expanse biome has empty carver and feature lists. do not assume vegetation, structures or other biome decoration is present merely because a biome is registered.

when adding a configured feature, verify every referenced configured and placed resource and follow the schema for the exact target Minecraft version. keep feature registration and biome inclusion as separate checks.

## testing biome distribution

use a consistent test method:

- choose a seed and record it.
- explore multiple locations and heights.
- record biome names and coordinates.
- repeat in a separate seed to check that the result is not a one-seed accident.
- distinguish a biome that is absent from a biome that is simply rare or difficult to reach.

## common mistake

if the terrain shape is wrong, do not immediately change biome climate values. first determine whether the terrain density is wrong or whether the biome source is selecting an unexpected biome. those are different systems and need different evidence.
