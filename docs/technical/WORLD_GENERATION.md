# world generation — technical breakdown

> this document explains how the current world generation system in The Veilborn is structured and how its different components interact.
>
> it focuses on the actual implementation in the repository, not just the intended world design. planned features, experimental settings and observed results are identified separately so they don't get confused with completed functionality.

## 1. overview

The Veilborn uses Minecraft's data-driven world generation system to create its custom dimension.

the current implementation is primarily defined through JSON resources rather than custom terrain-generation Java code. Minecraft's built-in noise-based chunk generator evaluates the configured density functions, samples the registered noise parameters, selects biomes through a multi-noise biome source and applies biome-dependent surface material rules.

the main parts of the system are:

| component | responsibility |
|---|---|
| dimension definition | connects the dimension to its generator and biome source |
| noise settings | defines vertical limits, default blocks, fluids, density functions and surface rules |
| island shape noise | supplies the noise field used to form terrain |
| climate noise | supplies values used for biome selection |
| multi-noise biome source | assigns biomes based on climate parameter ranges |
| material rules | determine which blocks appear at biome surfaces |
| Java entrypoint | initializes the mod and provides basic logging |

the current implementation is a prototype. the dimension and its worldgen resources are present, but the generated terrain still needs substantial testing and refinement.

## 2. repository structure

the relevant implementation is located in the following paths:

```text
src/
└── main/
    ├── java/
    │   └── com/hyagreev/veilborn/
    │       └── Veilborn.java
    │
    └── resources/
        └── data/
            └── veilborn/
                ├── dimension/
                │   └── the_veilborn.json
                │
                └── worldgen/
                    ├── biome/
                    │   ├── open_expanse.json
                    │   ├── silver_sea.json
                    │   ├── pale_wilds.json
                    │   ├── shattered_heights.json
                    │   ├── resonant_fields.json
                    │   ├── gravity_fracture.json
                    │   ├── fallen_monuments.json
                    │   ├── silent_remnants.json
                    │   ├── veiled_reach.json
                    │   └── outer_veil.json
                    │
                    ├── noise/
                    │   ├── island_shape.json
                    │   ├── climate_temperature.json
                    │   ├── climate_humidity.json
                    │   ├── climate_continentalness.json
                    │   ├── climate_erosion.json
                    │   └── climate_weirdness.json
                    │
                    └── noise_settings/
                        └── veilborn_islands.json
```

the separation is intentional:

- dimension configuration controls which worldgen systems are connected.
- noise settings control how terrain density and surface materials are evaluated.
- noise parameter files define the characteristics of individual noise fields.
- biome files define biome properties and effects.
- Java handles mod initialization rather than directly generating terrain.

this keeps most worldgen configuration outside the Java source code and makes individual parameters easier to modify and test.

## 3. dimension configuration

**file:** `src/main/resources/data/veilborn/dimension/the_veilborn.json`

the dimension is registered as:

```json
{
  "type": "minecraft:overworld",
  "generator": {
    "type": "minecraft:noise",
    "settings": "veilborn:veilborn_islands"
  }
}
```

the dimension uses Minecraft's overworld dimension type and a custom noise generator.

### 3.1 generator

the generator type is:

```json
"type": "minecraft:noise"
```

this means the dimension uses Minecraft's built-in noise-based chunk generation system.

the custom settings are referenced through:

```json
"settings": "veilborn:veilborn_islands"
```

this connects the dimension to the custom noise settings file:

`worldgen/noise_settings/veilborn_islands.json`

the dimension itself does not contain the complete terrain-generation logic. it points to the settings resource that defines that logic.

### 3.2 biome source

the biome source uses:

```json
"type": "minecraft:multi_noise"
```

this is important because biome placement is not currently defined through a manually written coordinate map.

instead, Minecraft compares sampled climate values against the parameter ranges assigned to each biome.

each biome entry contains a set of climate parameters:

- temperature
- humidity
- continentalness
- erosion
- weirdness
- depth
- offset

the values are used by the multi-noise biome source to determine which biome is the closest match for a sampled location.

all ten biome entries currently use a depth value of `0.0` and an offset of `0.0`.

## 4. noise settings

**file:** `src/main/resources/data/veilborn/worldgen/noise_settings/veilborn_islands.json`

this is the central configuration file for terrain generation.

it connects the island density system, climate noise, vertical terrain limits and biome-dependent surface materials.

### 4.1 dimension height

the current noise settings define:

```json
"noise": {
  "min_y": -64,
  "height": 384
}
```

this gives the generator a vertical range beginning at Y = -64 with a total height of 384 blocks.

the resulting configured vertical interval is:

- minimum Y: -64
- maximum Y: 319
- total vertical height: 384 blocks

this provides a large vertical space for terrain to exist in.

the density function does not need to fill the entire interval. it determines where solid terrain can actually appear.

### 4.2 sea level

```json
"sea_level": 24
```

the configured sea level is Y = 24.

the default fluid is:

```json
"default_fluid": {
  "id": "minecraft:water"
}
```

the default solid block is:

```json
"default_block": {
  "id": "minecraft:stone"
}
```

these are the default materials used by the noise settings. biome-specific surface rules can replace the surface material where their conditions match.

**important:** the current configuration still uses vanilla water as its default fluid. the planned silver fluid is not implemented by this setting.

### 4.3 mob generation

```json
"disable_mob_generation": false
```

mob generation has not been disabled by this setting.

this is separate from biome atmosphere and biome effects. those properties do not automatically determine whether the dimension's mob generation is enabled.

## 5. island density system

the central terrain-generation logic is located inside the `noise_router` object's `final_density` field.

the current system samples the same custom noise parameter at four different spatial scales and combines the resulting values using weighted addition.

it then combines this horizontal noise field with a vertical density envelope.

the result is a density function that controls where the generator can place solid terrain.

### 5.1 the island shape noise

**file:** `worldgen/noise/island_shape.json`

```json
{
  "base_octave": -3,
  "amplitude_modifiers": [
    1,
    0.7,
    0.35,
    0.18,
    0.09
  ],
  "octave_count": 5,
  "normalize": "legacy"
}
```

the island shape uses five noise octaves.

an octave is an individual frequency contribution to a noise field. combining multiple octaves allows the resulting field to contain variation at different scales.

the amplitude modifiers determine the relative contribution of those octave components.

the current configuration uses:

| octave | amplitude modifier |
|---|---:|
| 1 | 1.00 |
| 2 | 0.70 |
| 3 | 0.35 |
| 4 | 0.18 |
| 5 | 0.09 |

the first octave has the largest configured amplitude contribution, while later octaves contribute progressively less.

this gives the island shape noise multiple layers of variation instead of relying on one single-frequency field.

`base_octave` sets the starting octave for the noise configuration, while `normalize` specifies the normalization mode used by Minecraft.

the file defines the noise parameters. it does not independently create islands. the noise must be sampled and combined with density functions in the noise settings before it can affect terrain.

### 5.2 multi-scale sampling

inside `final_density`, the island shape noise is sampled four times.

the four samplers use these scale values:

| sampler | xz scale | y scale | weight |
|---|---:|---:|---:|
| A | 0.025 | 0.025 | 0.15 |
| B | 0.012 | 0.025 | 0.35 |
| C | 0.005 | 0.025 | 0.30 |
| D | 0.0025 | 0.025 | 0.20 |

all four samplers reference:

```json
"noise": "veilborn:island_shape"
```

the scale values change how the noise is sampled across space.

the XZ scale controls horizontal sampling frequency, while the Y scale controls vertical sampling frequency.

a larger coordinate scale causes the sampled noise to change more rapidly over a given distance. a smaller scale produces broader variation.

this means the four samplers contribute different horizontal patterns to the same density field.

the weights determine how strongly each sampler contributes to the combined result.

### 5.3 weighted noise composition

the four samplers are combined using `minecraft:add` and `minecraft:mul` density functions.

the current expression can be represented as:

```text
N =
    0.15 × noise(0.025, 0.025)
  + 0.35 × noise(0.012, 0.025)
  + 0.30 × noise(0.005, 0.025)
  + 0.20 × noise(0.0025, 0.025)
```

the expression is then shifted by a constant:

```text
N_adjusted = N - 0.08
```

the `-0.08` constant is implemented through a `minecraft:add` function with a constant value of `-0.08`.

this shifts the resulting density field downward.

the constant is part of the current experimental configuration. it should not be treated as a universally correct island threshold.

changing it can affect how much of the sampled space ends up above the solid-terrain density threshold.

### 5.4 why multiple scales are used

using multiple sampling scales gives the generator more control over the spatial structure of the terrain.

a single noise sampler would provide only one main spatial frequency pattern.

with four weighted samplers, the resulting field combines:

- relatively detailed horizontal variation
- medium-scale variation
- broad regional variation
- very broad horizontal variation

the result is intended to provide a more complex density field for island formation.

however, multi-scale noise alone does not guarantee separated floating islands.

the density function still needs to constrain the noise field vertically and produce suitable positive-density regions.

that is the purpose of the vertical density envelope.

## 6. vertical density envelope

the current generator uses multiple Y-axis gradients to restrict the terrain density to specific vertical regions.

these gradients are combined using `minecraft:min` and `minecraft:max` density functions.

there are three configured vertical bands.

| band | lower coordinate | peak coordinate | upper coordinate |
|---|---:|---:|---:|
| 1 | -22 | 38 | 98 |
| 2 | 40 | 112 | 184 |
| 3 | 126 | 182 | 238 |

each band is constructed from two gradients.

### 6.1 gradient construction

the first gradient rises from `-1` to `1`.

the second gradient falls from `1` to `-1`.

for the first band, the configuration is equivalent to:

```json
{
  "type": "minecraft:min",
  "left": {
    "type": "minecraft:gradient",
    "axis": "y",
    "tiling": "clamp_to_edge",
    "from_coordinate": -22,
    "to_coordinate": 38,
    "from_value": -1,
    "to_value": 1
  },
  "right": {
    "type": "minecraft:gradient",
    "axis": "y",
    "tiling": "clamp_to_edge",
    "from_coordinate": 38,
    "to_coordinate": 98,
    "from_value": 1,
    "to_value": -1
  }
}
```

the `minecraft:min` function combines the rising and falling gradients.

this creates a vertically bounded density envelope with its highest value around the middle coordinate.

the other two bands use the same structure with different Y coordinates.

### 6.2 combining the bands

the three vertical envelopes are combined using `minecraft:max`.

conceptually:

```text
E = max(B1, B2, B3)
```

where:

- `B1` is the first vertical band
- `B2` is the second vertical band
- `B3` is the third vertical band

using `max` allows the density envelope to retain the strongest value from the three configured bands.

this creates three separate vertical regions where the island density field can potentially produce solid terrain.

the bands are not three independently generated islands. they are vertical density regions applied across the dimension.

the horizontal noise field still determines where terrain appears within those regions.

### 6.3 clamp-to-edge behaviour

the gradients use:

```json
"tiling": "clamp_to_edge"
```

this controls how the gradient behaves outside its configured coordinate interval.

the gradient does not continue extending indefinitely as a repeating pattern.

this matters because the vertical density envelope needs to behave predictably outside the intended gradient intervals.

## 7. final density composition

the final density function combines the adjusted multi-scale island noise with the vertical density envelope.

the current top-level structure is:

```json
{
  "type": "minecraft:min",
  "left": {
    "...": "adjusted multi-scale island noise"
  },
  "right": {
    "...": "combined vertical density envelope"
  }
}
```

conceptually:

```text
final_density = min(N_adjusted, E)
```

where:

- `N_adjusted` is the weighted island noise after the `-0.08` adjustment.
- `E` is the maximum of the three vertical density bands.

Minecraft evaluates the resulting density field to determine where solid terrain can exist.

in general:

- positive density values represent solid terrain regions
- negative density values represent empty regions
- the density boundary separates the two

the `min` function is important here.

it means the final density cannot exceed either input. the island noise and the vertical envelope must both permit positive density for solid terrain to appear.

this is the central mechanism currently responsible for the dimension's terrain shape.

**current limitation:** the presence of three vertical bands does not prove that the generated world will contain three clean layers of floating islands. the shape, size, separation and continuity of the terrain depend on the actual sampled density values.

## 8. climate noise system

the dimension has five custom climate noise parameters.

| noise resource | purpose |
|---|---|
| `climate_temperature` | temperature variation |
| `climate_humidity` | humidity variation |
| `climate_continentalness` | continentalness variation |
| `climate_erosion` | erosion variation |
| `climate_weirdness` | weirdness variation |

these are referenced by the `noise_router`.

the current climate noise files all use four octaves and legacy normalization.

### 8.1 temperature

**file:** `worldgen/noise/climate_temperature.json`

```json
{
  "base_octave": -4,
  "amplitude_modifiers": [
    1,
    0.5,
    0.25,
    0.125
  ],
  "octave_count": 4,
  "normalize": "legacy"
}
```

temperature uses a four-octave noise configuration with progressively smaller amplitude modifiers.

### 8.2 humidity

**file:** `worldgen/noise/climate_humidity.json`

```json
{
  "base_octave": -5,
  "amplitude_modifiers": [
    1,
    0.6,
    0.3,
    0.15
  ],
  "octave_count": 4,
  "normalize": "legacy"
}
```

humidity uses a different starting octave and amplitude distribution from temperature.

### 8.3 continentalness

**file:** `worldgen/noise/climate_continentalness.json`

```json
{
  "base_octave": -3,
  "amplitude_modifiers": [
    1,
    0.7,
    0.4,
    0.2
  ],
  "octave_count": 4,
  "normalize": "legacy"
}
```

continentalness uses four octaves with decreasing amplitude contributions.

### 8.4 erosion

**file:** `worldgen/noise/climate_erosion.json`

```json
{
  "base_octave": -4,
  "amplitude_modifiers": [
    1,
    0.65,
    0.3,
    0.12
  ],
  "octave_count": 4,
  "normalize": "legacy"
}
```

erosion has its own noise configuration and is sampled separately from the other climate fields.

### 8.5 weirdness

**file:** `worldgen/noise/climate_weirdness.json`

```json
{
  "base_octave": -3,
  "amplitude_modifiers": [
    1,
    0.55,
    0.3,
    0.15
  ],
  "octave_count": 4,
  "normalize": "legacy"
}
```

weirdness provides another independent climate parameter for biome selection.

### 8.6 climate sampling scales

the climate noises are sampled through the noise router using these XZ scales:

| climate parameter | noise resource | xz scale | y scale |
|---|---|---:|---:|
| temperature | `climate_temperature` | 0.002 | 0 |
| humidity | `climate_humidity` | 0.002 | 0 |
| continentalness | `climate_continentalness` | 0.001 | 0 |
| erosion | `climate_erosion` | 0.003 | 0 |
| weirdness | `climate_weirdness` | 0.004 | 0 |

all five climate samplers use a Y scale of `0`.

this means their sampling is configured without vertical coordinate variation through the noise sampler.

the climate fields therefore provide horizontal variation rather than separate climate values for every vertical layer.

## 9. multi-noise biome distribution

**file:** `dimension/the_veilborn.json`

the dimension's biome source uses ten biome entries.

each entry has a range for each climate parameter.

these ranges determine the climate region associated with that biome.

### 9.1 current biome parameter ranges

the following values are taken directly from the current dimension JSON.

| biome | temperature | humidity | continentalness | erosion | weirdness |
|---|---|---|---|---|---|
| open_expanse | 0.2 to 0.9 | -0.8 to 0.3 | -0.8 to 0.2 | -0.4 to 0.7 | -0.6 to 0.6 |
| silver_sea | -0.2 to 0.8 | 0.3 to 1.0 | -1.0 to -0.3 | 0.2 to 1.0 | -0.5 to 0.5 |
| pale_wilds | -0.4 to 0.4 | -0.4 to 0.4 | -0.4 to 0.5 | -0.2 to 0.6 | -0.3 to 0.4 |
| shattered_heights | -0.6 to 0.2 | -0.8 to 0.2 | 0.3 to 1.0 | -1.0 to -0.3 | 0.2 to 1.0 |
| resonant_fields | 0.4 to 1.0 | 0.1 to 0.8 | -0.2 to 0.5 | -0.2 to 0.6 | -0.2 to 0.4 |
| gravity_fracture | -1.0 to -0.2 | -0.7 to 0.3 | 0.2 to 1.0 | -0.8 to 0.0 | 0.4 to 1.0 |
| fallen_monuments | -0.4 to 0.4 | -0.2 to 0.5 | 0.2 to 0.9 | -0.3 to 0.4 | -0.8 to -0.1 |
| silent_remnants | -1.0 to -0.3 | -0.3 to 0.5 | -0.2 to 0.6 | -0.4 to 0.5 | -0.8 to -0.2 |
| veiled_reach | -0.2 to 0.5 | 0.6 to 1.0 | 0.4 to 1.0 | -0.6 to 0.2 | 0.5 to 1.0 |
| outer_veil | -1.0 to -0.4 | -1.0 to 0.1 | -1.0 to -0.3 | -1.0 to -0.3 | -1.0 to -0.3 |

all ten entries currently use:

```json
"depth": 0.0,
"offset": 0.0
```

### 9.2 how biome selection works

the biome source samples the climate values and compares them against the biome parameter definitions.

the biome source then selects the biome whose parameter definition is the closest match to the sampled climate point.

this is different from a simple fixed-coordinate biome layout.

a biome's presence is influenced by the climate noise fields and the ranges defined in the biome source.

### 9.3 overlapping parameter ranges

the current ranges overlap in several places.

for example, `open_expanse` and `pale_wilds` share portions of their temperature, humidity, continentalness, erosion and weirdness ranges.

this is not automatically an error.

multi-noise selection uses the full parameter space rather than evaluating each range as an isolated independent condition.

however, overlapping ranges can make biome distribution difficult to predict without examining actual sampled climate values.

this is something that should be checked during in-game testing.

### 9.4 biome distribution is not terrain distribution

the biome source and the terrain density function have different responsibilities.

the biome source decides which biome is assigned to a location.

the density function decides whether that location contains solid terrain.

a biome can therefore be assigned to a location that is currently empty space.

this distinction is especially important for a dimension built around floating islands.

the biome source does not automatically create islands, and the island density function does not automatically create biome boundaries.

both systems need to work together.

## 10. biome surface material rules

the noise settings contain a `material_rule` sequence.

this sequence checks the biome at the current location and applies a surface material rule when the biome matches.

the current configuration contains surface rules for all ten biome entries.

| biome | configured surface block |
|---|---|
| open_expanse | calcite |
| silver_sea | quartz block |
| pale_wilds | bone block |
| shattered_heights | andesite |
| resonant_fields | amethyst block |
| gravity_fracture | deepslate |
| fallen_monuments | tuff |
| silent_remnants | polished deepslate |
| veiled_reach | light gray concrete |
| outer_veil | crying obsidian |

the fallback material is stone.

### 10.1 rule sequence

each biome rule follows the same general structure:

1. check whether the current biome matches the target biome.
2. evaluate the surface-depth condition.
3. return the configured biome surface block when the first condition matches.
4. evaluate the additional surface-depth condition and return stone where it matches.
5. continue through the material rule sequence if no earlier rule applies.

for example, the `open_expanse` rule uses calcite:

```json
{
  "type": "minecraft:condition",
  "if_true": {
    "type": "minecraft:biome",
    "biome_is": [
      "veilborn:open_expanse"
    ]
  },
  "then_run": {
    "type": "minecraft:sequence",
    "sequence": [
      {
        "type": "minecraft:condition",
        "if_true": {
          "type": "minecraft:stone_depth",
          "offset": 0,
          "add_surface_depth": false,
          "secondary_depth_range": 0,
          "surface_type": "floor"
        },
        "then_run": {
          "type": "minecraft:block",
          "result_state": {
            "id": "minecraft:calcite"
          }
        }
      },
      {
        "type": "minecraft:condition",
        "if_true": {
          "type": "minecraft:stone_depth",
          "offset": 0,
          "add_surface_depth": true,
          "secondary_depth_range": 0,
          "surface_type": "floor"
        },
        "then_run": {
          "type": "minecraft:block",
          "result_state": {
            "id": "minecraft:stone"
          }
        }
      }
    ]
  }
}
```

### 10.2 stone depth conditions

the material rules use `minecraft:stone_depth` with:

- `offset: 0`
- `secondary_depth_range: 0`
- `surface_type: "floor"`

the first condition has:

```json
"add_surface_depth": false
```

the second condition has:

```json
"add_surface_depth": true
```

these are separate surface-depth checks.

the current rules are intended to apply a biome-specific material at the floor surface and use stone for the additional depth condition.

the exact resulting material distribution still needs to be validated in-game. the JSON structure alone is not proof that the surface layering looks correct.

### 10.3 fallback material

the final rule in the sequence is:

```json
{
  "type": "minecraft:block",
  "result_state": {
    "id": "minecraft:stone"
  }
}
```

this provides a fallback material when none of the preceding biome-specific rules match.

## 11. biome definitions

the biome JSON files define the properties of individual biomes.

for example, the current `open_expanse.json` contains:

```json
{
  "has_precipitation": false,
  "temperature": 0.55,
  "downfall": 0,
  "effects": {
    "fog_color": 14280434,
    "sky_color": 12178920,
    "water_color": 12049637,
    "water_fog_color": 12049637,
    "mood_sound": {
      "sound": "minecraft:ambient.cave",
      "tick_delay": 6000,
      "block_search_extent": 8,
      "offset": 2
    }
  },
  "carvers": [],
  "features": []
}
```

### 11.1 precipitation and climate properties

`has_precipitation` controls whether precipitation is enabled for the biome.

`temperature` and `downfall` define the biome's own climate properties.

these are separate from the custom climate noise fields used by the dimension's multi-noise biome source.

the biome source uses its own sampled climate values to select biomes. the biome JSON then defines the properties of the selected biome.

### 11.2 visual effects

the effects section contains:

- fog color
- sky color
- water color
- water fog color
- mood sound

these values control visual and ambient properties of the biome.

the current Open Expanse mood sound uses:

```json
"sound": "minecraft:ambient.cave"
```

with a tick delay of 6000.

### 11.3 carvers and features

the current Open Expanse biome contains:

```json
"carvers": [],
"features": []
```

there are no configured biome carvers or placed features in this biome file.

this means the biome file currently does not add configured vegetation, structures or other placed features through those lists.

this should not be confused with the dimension's terrain density generation, which is handled separately through the noise settings.

## 12. java initialization

**file:** `src/main/java/com/hyagreev/veilborn/Veilborn.java`

the Java entrypoint is intentionally small.

the class implements Fabric's `ModInitializer` interface.

```java
public final class Veilborn implements ModInitializer {
    public static final String MOD_ID = "veilborn";
    public static final Logger LOGGER =
        LoggerFactory.getLogger(MOD_ID);

    @Override
    public void onInitialize() {
        LOGGER.info("The Veilborn prototype has loaded.");
        LOGGER.info("Test access: /execute in veilborn:the_veilborn run spreadplayers 0 0 1 10 false @s");
    }
}
```

### 12.1 mod initialization

Fabric calls `onInitialize()` when the mod is initialized.

the current implementation logs:

- a message confirming that The Veilborn prototype has loaded
- a test command for accessing the dimension

### 12.2 data-driven architecture

the Java entrypoint does not currently implement the island density calculations.

those calculations are defined in the JSON noise settings.

the same applies to biome selection and surface material rules.

this means the current worldgen architecture relies heavily on Minecraft's built-in data-driven systems.

this is a deliberate architectural choice for the prototype, allowing the terrain configuration to be modified without implementing an entirely custom chunk generator in Java.

## 13. build configuration

the project uses Fabric Loom and Gradle.

the current `build.gradle` defines:

```gradle
plugins {
    id 'net.fabricmc.fabric-loom' version "${loom_version}"
    id 'maven-publish'
}
```

the Java toolchain is configured for Java 25:

```gradle
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(25)
    }
}
```

the compiler also uses:

```gradle
options.release = 25
options.encoding = 'UTF-8'
```

the Minecraft and Fabric Loader versions are provided through Gradle properties.

the build configuration is separate from world generation itself, but it determines the environment in which the mod is compiled.

## 14. current implementation status

this section separates what is present in the repository from what has actually been demonstrated through testing.

| system | current status |
|---|---|
| custom dimension definition | implemented in JSON |
| noise-based generator reference | implemented in JSON |
| island shape noise parameters | implemented in JSON |
| four-scale island noise composition | implemented in JSON |
| three vertical density bands | implemented in JSON |
| five climate noise parameters | implemented in JSON |
| multi-noise biome source | implemented in JSON |
| ten biome entries | implemented in JSON |
| biome-specific surface material rules | implemented in JSON |
| Java mod initialization | implemented |
| successful project build | confirmed by current development testing |
| stable floating-island generation | not yet confirmed |
| correct biome distribution in-game | requires further testing |
| correct surface layering | requires further testing |
| custom silver fluid | not implemented by the current default-fluid configuration |
| complete biome features and structures | not established by the current worldgen configuration |

a successful build confirms that the project compiles and packages successfully. it does not prove that the resulting terrain is visually or structurally correct.

## 15. current testing observations

### 15.1 calcite island test

the latest reported in-game test produced a very large island made of calcite, without the expected variety of terrain.

this is an important observation because the current configuration contains:

- four island noise samplers
- three vertical density bands
- ten biome parameter entries
- ten biome-specific surface material rules

the result indicates that the current setup is not yet producing the intended variety of terrain.

it does not, by itself, identify which part of the system is responsible.

### 15.2 possible areas to investigate

the next debugging pass should examine the systems independently rather than changing multiple values at once.

**density field**

- inspect whether the multi-scale noise field has enough variation.
- check how often the adjusted noise remains positive.
- verify whether the vertical envelope produces the intended separated regions.
- check whether the density field is producing one large connected region instead of multiple separated regions.

**biome source**

- verify that the sampled climate values are reaching the expected parameter ranges.
- check whether the biome source is distributing all ten biomes.
- inspect whether overlapping climate ranges are producing an unexpected distribution.

**surface rules**

- verify whether the biome-specific surface rules are being applied.
- check whether the Open Expanse biome is covering more of the generated terrain than expected.
- inspect the relationship between biome assignment and the calcite surface material.

**in-game testing**

- test multiple world seeds.
- inspect different horizontal coordinates.
- inspect different vertical levels.
- compare the generated terrain against the configured density bands.
- record which biome is assigned to each tested area.

these checks should be performed before making large changes to the noise parameters.

## 16. recommended debugging sequence

the following sequence keeps the debugging process controlled.

### stage 1 — validate the vertical density envelope

the first priority should be confirming that the three vertical bands behave as intended.

the current configuration contains three separate Y-axis regions, but their existence in JSON does not guarantee the desired in-game result.

verify the density behaviour before changing the climate system.

### stage 2 — validate island separation

once the vertical regions are understood, investigate the horizontal noise composition.

the four sampling scales and their weights should be examined individually.

the goal is to understand whether the resulting density field can produce separated terrain regions rather than one large continuous mass.

### stage 3 — validate biome distribution

after the terrain shape is understood, test the multi-noise biome source.

check whether the climate noise values and biome parameter ranges are producing a useful distribution.

avoid changing the density function and climate ranges simultaneously. doing so would make the results much harder to diagnose.

### stage 4 — validate surface materials

once multiple biomes are confirmed in-game, test the surface material rules.

the different biome materials should appear in the correct regions and should not unintentionally cover entire landmasses.

### stage 5 — test consistency

repeat the tests with multiple seeds and at different coordinates.

a single successful world is not enough to establish that the generator is reliable.

the goal is to produce a configuration that behaves consistently across different generated regions.

## 17. known limitations

the current implementation has several limitations that should remain visible during development.

### terrain shape

the density function is experimental and has not yet been demonstrated to produce the intended island distribution reliably.

### biome distribution

the climate parameter ranges are configured, but their actual in-game distribution still needs validation.

### surface material coverage

the surface rules are present, but the latest reported calcite result shows that material distribution needs more testing.

### biome features

the current Open Expanse biome has empty carver and feature lists.

the presence of a biome definition does not mean that all of its planned vegetation, structures or environmental details have been implemented.

### custom fluid

the current default fluid is vanilla water.

the silver fluid remains a separate planned feature and should not be described as implemented by the current dimension configuration.

### prototype architecture

the current implementation relies on built-in Minecraft worldgen systems.

custom Java terrain-generation logic has not been added to the current entrypoint.

## 18. future technical improvements

the following are possible development directions, not claims about completed functionality.

- improve density-field control to produce more reliable island separation.
- refine the vertical density envelope and its transition regions.
- evaluate whether the four noise scales provide the intended range of terrain variation.
- improve climate parameter distribution and reduce unwanted biome clustering.
- validate biome-specific surface material application.
- add automated checks for worldgen JSON validity.
- maintain reproducible seed-based test cases.
- record terrain-generation changes and their in-game results.
- investigate custom density functions or Java-side generation only if the data-driven approach becomes insufficient.

## 19. source files

the following files define the current implementation described in this document.

| file | role |
|---|---|
| `src/main/resources/data/veilborn/dimension/the_veilborn.json` | dimension and biome source |
| `src/main/resources/data/veilborn/worldgen/noise_settings/veilborn_islands.json` | noise router, density functions and material rules |
| `src/main/resources/data/veilborn/worldgen/noise/island_shape.json` | island shape noise parameters |
| `src/main/resources/data/veilborn/worldgen/noise/climate_temperature.json` | temperature noise parameters |
| `src/main/resources/data/veilborn/worldgen/noise/climate_humidity.json` | humidity noise parameters |
| `src/main/resources/data/veilborn/worldgen/noise/climate_continentalness.json` | continentalness noise parameters |
| `src/main/resources/data/veilborn/worldgen/noise/climate_erosion.json` | erosion noise parameters |
| `src/main/resources/data/veilborn/worldgen/noise/climate_weirdness.json` | weirdness noise parameters |
| `src/main/resources/data/veilborn/worldgen/biome/` | individual biome definitions |
| `src/main/java/com/hyagreev/veilborn/Veilborn.java` | Fabric initialization |

---

## 20. conclusion

the current Veilborn world generator is built around a data-driven noise architecture.

its terrain system combines four differently scaled samples of a shared island shape noise parameter, applies a weighted density composition and constrains the result using three vertical density bands.

a separate climate system samples five noise parameters and supplies values to a multi-noise biome source containing ten biome definitions.

finally, biome-dependent material rules determine which blocks are used at the terrain surface.

the architecture is already split into clear components, which makes it possible to investigate terrain density, climate distribution and surface materials independently.

the main challenge at this stage is not adding more worldgen files. it is making the existing systems produce the intended results consistently.

**the next major technical milestone is reliable, testable terrain generation — especially island separation, vertical distribution and biome coverage.**
