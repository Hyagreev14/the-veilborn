# developer handbook

welcome to the developer handbook for The Veilborn.

this folder is for the people who build, debug, test, document and maintain the mod. it is meant to help the project make sense after a break, and to help another developer understand the repository without needing a live explanation from the person who started it.

## start here

if this is your first time working on the project, read these in order:

1. [getting started](getting-started.md) — environment requirements and the first build.
2. [project architecture](project-architecture.md) — where code, resources and configuration live.
3. [development workflow](development-workflow.md) — how to make a change without losing track of it.
4. [code conventions](code-conventions.md) — naming, formatting and repository habits.
5. [contributing](contributing.md) — how to prepare work for someone else to review.

you do not need to read every page before making a small documentation change. use the page that matches the work you are doing.

## reference pages

| page | use it when |
|---|---|
| [world-generation pipeline](worldgen-pipeline.md) | changing dimension, noise, density or biome-source data |
| [biome development](biome-development.md) | adding or changing a biome |
| [dimension development](dimension-development.md) | changing dimension registration or generator connections |
| [debugging](debugging.md) | a build, launch or world-generation test fails |
| [testing](testing.md) | deciding what evidence is needed before calling a change successful |
| [build and release](build-and-release.md) | building artifacts or preparing a release |
| [adding features](adding-features.md) | planning a new feature from idea to implementation |
| [troubleshooting](troubleshooting.md) | checking known failure patterns and recovery steps |

## project facts

the current project targets Minecraft Java Edition **26.3** and uses **Fabric**. the build uses Java **25**, Fabric Loom, Gradle and the Gradle Wrapper. the mod namespace is `veilborn`.

the current world-generation work is a prototype. it uses Minecraft's data-driven noise generator, custom noise settings, a multi-noise biome source and custom biome resources. a successful Gradle build and the `validateWorldgen` task are useful checks, but neither proves that the dimension loads correctly or that terrain looks right in-game.

## documentation rules

- treat source code and resource files as the implementation authority.
- treat design documents as intended direction, not proof of implementation.
- record the exact command, file and observed result when documenting a workflow.
- mark uncertain details as uncertain instead of filling gaps with guesses.
- update the relevant page when a workflow or architecture changes.
- keep useful failed experiments. a short record of what failed and what was observed can save hours later.

this handbook will change as the project changes. if a page disagrees with the current repository, verify the implementation and correct the page rather than blindly following stale instructions.
