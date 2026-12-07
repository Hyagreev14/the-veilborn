# dimension development

this page covers the dimension-level connection between Minecraft's dimension definition, generator and world-generation resources.

## current prototype

the current dimension identifier is:

```text
veilborn:the_veilborn
```

the documented dimension definition is:

```text
src/main/resources/data/veilborn/dimension/the_veilborn.json
```

the prototype uses the vanilla Overworld dimension type and a custom noise generator configuration. the generator points to the Veilborn noise settings and uses a multi-noise biome source.

this is a technical prototype, not the final dimension experience. the final entrance, custom silver fluid and several planned gameplay systems are not established by the current dimension definition.

## understand the connection

before editing the dimension JSON, identify:

- the dimension type identifier.
- the generator type.
- the noise-settings identifier.
- the biome-source type.
- every biome entry and its referenced biome resource.

each identifier must resolve to a resource or built-in type that Minecraft recognizes. changing a filename without changing its references can break resource resolution.

## changing the dimension

make dimension changes deliberately. a dimension-level change can affect newly generated chunks and may interact with existing test worlds. use a disposable test world and keep backups of worlds that matter.

when changing the generator or dimension type:

1. inspect the current JSON and the target Minecraft 26.3 schema.
2. identify all resources and systems that depend on the current setting.
3. make the smallest change that tests the intended idea.
4. run the worldgen validator and full build.
5. launch a Fabric 26.3 test instance.
6. create a new test world or use a controlled test setup.
7. capture the exact error or observed behavior.

## test access

the current `DEVELOPMENT.md` describes a temporary developer command for entering the prototype dimension:

```mcfunction
/execute in veilborn:the_veilborn run spreadplayers 0 0 1 10 false @s
```

it also documents a command for returning to the Overworld:

```mcfunction
/execute in minecraft:overworld run spreadplayers 0 0 1 10 false @s
```

these are development conveniences, not the final survival entrance. check `DEVELOPMENT.md` for the latest instructions before using them.

## dimension versus world-generation bugs

if the dimension cannot be entered or loaded, inspect registration, resource identifiers, data loading and runtime logs first.

if the dimension loads but terrain is incorrect, inspect noise settings, density functions, biome selection and surface rules. do not treat every visual issue as a dimension-registration issue.

## record decisions

for a lasting dimension change, document why the type or generator was changed, which resource identifiers were affected, how it was tested and whether old test worlds remain compatible.
