# code conventions

these conventions are intended to keep the repository understandable as it grows. follow the existing style in a file unless a deliberate cleanup is being made.

## general rules

- prefer clear names over clever abbreviations.
- keep one logical responsibility per class, method or data file where practical.
- avoid duplicating configuration values when a shared project property already exists.
- do not add a dependency for a task the JDK, Gradle or existing project code can already handle.
- comment on why a non-obvious decision exists, not what the next line literally does.
- keep experimental code clearly identified as experimental.

## Java

the project uses Java 25 for compilation. follow the formatting and naming patterns already present in nearby Java files.

recommended naming:

| element | convention | example |
|---|---|---|
| class / interface | PascalCase | `Veilborn` |
| method | lowerCamelCase | `registerContent` |
| local variable | lowerCamelCase | `noiseSettings` |
| constant | follow established project style | inspect nearby declarations |

do not invent a new registration pattern without checking how the existing entrypoint and Fabric APIs are used.

## resource identifiers

the project namespace is `veilborn`. resource identifiers should use the namespace and path expected by the resource type, for example:

```text
veilborn:the_veilborn
veilborn:veilborn_islands
```

use lowercase snake_case for resource filenames and identifiers unless Minecraft's resource schema requires otherwise. a resource identifier must match the actual file path and filename.

## JSON

- use valid JSON, not JSON5 or JavaScript object syntax.
- quote string keys and string values.
- do not leave trailing commas.
- preserve the schema expected by the target Minecraft version.
- keep numeric ranges ordered where the schema and project validator expect ascending values.
- avoid formatting-only changes mixed into a behavioral change.

the project's `validateWorldgen` task parses Veilborn JSON and checks selected cross-resource references. it is not a complete schema validator for Minecraft.

## Gradle

keep version values in the existing project properties where the build already expects them. do not hardcode a second copy of the Minecraft, Loader, Loom or mod version in a task unless there is a clear reason.

use the Gradle Wrapper commands so contributors run the pinned Gradle distribution.

## Markdown documentation

the repository intentionally contains lowercase headings and informal lowercase prose in some documents. preserve the style of the document being edited; do not automatically capitalize every heading.

documentation should:

- use relative links for files within the repository.
- include exact commands in fenced code blocks.
- distinguish implemented behavior from plans.
- name the source path for important implementation claims.
- include a status note when a document is provisional or legacy.
- avoid claiming a test passed unless there is evidence that it did.

## comments and TODOs

a TODO should explain the missing work or decision, not just say `TODO`. if it has become obsolete, remove it or replace it with the current status. do not leave temporary debugging output in normal runtime paths.
