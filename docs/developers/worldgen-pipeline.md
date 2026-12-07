# world-generation pipeline

this page gives a developer-level map of how the current dimension's data-driven world generation is connected.

for the deeper density-function discussion, see [the technical world-generation breakdown](../technical/WORLD_GENERATION.md). this page focuses on the order of responsibility and where to inspect a change.

## resource flow

the current prototype uses Minecraft's built-in noise-based chunk generator. the high-level connection is:

```text
dimension definition
        |
        v
noise generator + biome source
        |
        +----------------------------+
        |                            |
        v                            v
noise settings                 multi-noise biome source
        |                            |
        v                            v
noise router / density          climate parameter matching
        |                            |
        v                            v
terrain density                selected biome
        |                            |
        +--------------+-------------+
                       |
                       v
             terrain and biome context
                       |
                       v
               surface material rules
```

this is a conceptual map. Minecraft's chunk-generation pipeline has additional internal stages; this diagram is not a complete engine execution trace.

## where to inspect

the current documented resource locations are:

- dimension: `src/main/resources/data/veilborn/dimension/the_veilborn.json`
- noise settings: `src/main/resources/data/veilborn/worldgen/noise_settings/veilborn_islands.json`
- noise parameters: `src/main/resources/data/veilborn/worldgen/noise/`
- biome definitions: `src/main/resources/data/veilborn/worldgen/biome/`

verify these paths against the current repository before creating or moving resources.

## dimension connection

the dimension definition selects the noise generator, its noise-settings identifier and its biome source. a broken identifier can prevent Minecraft from resolving the resource even when the referenced JSON file itself is valid.

when changing a resource name, search for every reference to the old identifier and update them together.

## terrain density

the noise settings contain the terrain-generation configuration, including the noise router and density functions. the current experiment combines sampled noise with vertical constraints to attempt floating-island terrain.

density functions determine where the generator considers terrain solid. the intended visual result is not guaranteed by the shape of the JSON alone. the latest reported in-game observation was a very large calcite mass rather than the intended collection of separated floating islands. treat that as an observed test result, not proof of one particular cause.

when investigating terrain:

1. inspect the final density expression and trace its inputs.
2. inspect the sign and scale of each contributing term.
3. inspect vertical constraints and transition ranges.
4. change one variable or expression at a time.
5. compare the same seed and coordinates where possible.
6. record the generated result.

## biome selection

the multi-noise biome source uses climate parameters to choose among biome entries. biome definitions provide biome properties and effects; they do not automatically create terrain shapes, structures or vegetation.

when a biome does not appear where expected, inspect both the biome source parameter ranges and the climate noise inputs. changing a biome JSON alone may not change where that biome is selected.

## surface materials

surface rules choose material based on configured conditions and context. a block appearing across a large region may be caused by a broad or incorrectly ordered rule, but it may also be related to the generated terrain context. inspect the actual rule tree before assuming the material rule is the only cause.

## validation boundaries

`validateWorldgen` checks JSON parsing and selected resource relationships. Minecraft still performs its own codec and runtime processing. only a successful game load and an in-game inspection can establish that the generator behaves as expected.

## change discipline

do not add more noises, biomes or surface branches just to make the configuration look more complex. first identify which part of the current pipeline is responsible for the observed behavior.
