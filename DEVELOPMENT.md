# The Veilborn — first playable prototype

This is the first code scaffold for Minecraft Java Edition 26.3 with Fabric.

## Current scope

- A minimal Fabric mod entry point.
- A separate dimension ID: `veilborn:the_veilborn`.
- The dimension uses the vanilla Overworld dimension type, with a custom multi-noise biome source.
- A custom noise-settings resource and six custom noise definitions form the first data-driven floating-island terrain experiment.
- Ten custom biome definitions are registered in the dimension's biome source.
- Terrain shape and biome placement still need in-game inspection and tuning; a successful Gradle build alone does not prove Minecraft accepts every world-generation codec or that the terrain looks correct.
- The custom silver fluid, final lore-based entrance, and biome decoration features are **not implemented yet**.

## Requirements

- Minecraft Java Edition 26.3.
- A Java 25 JDK.
- Internet access for the first Gradle Wrapper build.
- PowerShell on Windows.

## Build and validate on Windows

Open PowerShell in the repository folder and run:

```powershell
.\gradlew.bat build
```

The build automatically runs the `validateWorldgen` task before packaging. This checks:

- Every Veilborn JSON resource parses successfully.
- The dimension points to an existing noise-settings resource.
- Every biome in the multi-noise source has a matching biome JSON file, and no biome file is left unreferenced.
- Climate parameter ranges contain two numeric values in ascending order.
- Every custom noise referenced by the noise router has a matching noise definition.
- Vertical noise bounds use positive, 16-block-aligned section dimensions.

You can run the data checks on their own:

```powershell
.\gradlew.bat validateWorldgen
```

These are project-level consistency checks, not a replacement for Minecraft's runtime codec validation or an in-game terrain test.

The Gradle Wrapper downloads the pinned Gradle 9.6.0 distribution on first use and reuses it afterward. The mod JAR should appear under `build\libs\`.

To clean generated build output:

```powershell
.\gradlew.bat clean
```

If the build fails, keep the complete error output; do not guess at dependency versions.

## Test in Minecraft

1. Build the project.
2. Copy the non-*-sources JAR from `build\libs\` into the `mods` folder of a Fabric 26.3 test instance.
3. Launch the game and enter a world with cheats enabled. **Back up any world you care about first.**
4. In chat, enter:

   ```mcfunction
   /execute in veilborn:the_veilborn run spreadplayers 0 0 1 10 false @s
   ```

   This asks Minecraft to place you at a safe surface position in the prototype dimension.

5. To return to the Overworld, enter:

   ```mcfunction
   /execute in minecraft:overworld run spreadplayers 0 0 1 10 false @s
   ```

These are temporary developer commands, not the final survival entrance. If Minecraft reports that the dimension is unknown, or the game fails to load, capture the exact error and latest log so the prototype can be corrected.

## Next milestone

After the dimension loads reliably and its terrain is inspected in-game, tune the floating-island density profile and add a small set of deliberate island shapes. The silver fluid should be developed after that foundation works.