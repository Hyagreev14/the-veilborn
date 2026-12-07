# build and release

this page records the current build setup and a cautious release workflow.

## version sources

the exact tool and mod versions are stored in:

- `gradle.properties` — Minecraft, Fabric Loader, Loom and mod version properties.
- `build.gradle` — plugin application, dependencies, Java toolchain and resource processing.
- `settings.gradle` — Gradle project name and plugin repositories.
- `gradle/wrapper/` — pinned Gradle distribution.

the current configuration targets Minecraft 26.3 and Java 25. use the repository files as the source of truth for exact dependency versions.

## build commands

Windows:

```powershell
.\gradlew.bat build
```

run world-generation validation separately:

```powershell
.\gradlew.bat validateWorldgen
```

clean generated output and rebuild:

```powershell
.\gradlew.bat clean
.\gradlew.bat build
```

the build output is expected under `build\libs\`. choose the normal mod JAR rather than the sources JAR for a game test.

## versioning

the project README describes Semantic Versioning (SemVer) for mod releases. the mod version is separate from the Minecraft version.

examples of the intended format include:

- `0.1.0-alpha.1`
- `0.1.0-alpha.2`
- `0.1.0`

do not bump a release version just because a commit was created. use a version change when preparing a meaningful project release and update the relevant metadata consistently.

## release readiness

before preparing a release:

1. inspect the current README and development scope.
2. confirm the target Minecraft and Fabric compatibility.
3. run `validateWorldgen`.
4. run the full Gradle build.
5. test the built JAR in a clean matching Fabric instance.
6. inspect important dimension and biome behavior in-game.
7. review the Git diff and working tree.
8. update release notes with implemented features, limitations and known issues.
9. make sure the license and required metadata are present.

## what not to claim

a successful build is not proof that every planned feature exists. do not describe the silver fluid, final dimension entrance, biome decoration, gravity mechanics or other design goals as implemented unless the code and in-game test support that statement.

## artifact handling

do not commit generated JARs or build directories unless the repository's release process explicitly requires them. keep source, configuration and release artifacts distinct. use GitHub releases or the project's chosen distribution method when a public build is actually ready.
