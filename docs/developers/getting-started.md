# getting started

this page takes a developer from a fresh checkout to a local build of The Veilborn.

## required environment

the current project configuration specifies:

- Minecraft Java Edition **26.3** as the target game version.
- **Fabric** as the mod loader.
- **Java 25** for compilation and the Gradle toolchain.
- PowerShell on Windows for the commands shown below.
- internet access for the first Gradle Wrapper build, because Gradle may need to download its pinned distribution and dependencies.

the exact dependency versions are stored in the repository. do not copy versions from an unrelated tutorial or a different Minecraft release.

## get the repository

clone the repository and enter its directory:

```powershell
git clone https://github.com/Hyagreev14/the-veilborn.git
cd the-veilborn
```

if the repository is already present, enter its directory and inspect the current branch and working tree before changing anything:

```powershell
git status
git branch --show-current
```

do not start work on top of unexplained local modifications. find out what they are first.

## verify Java

check the active Java runtime:

```powershell
java -version
```

the project currently targets Java 25. if the reported version does not match, check which JDK is installed and which one PowerShell is finding through PATH. do not change the project toolchain just to make a random local JDK work.

## first build

from the repository root, run:

```powershell
.\gradlew.bat build
```

the Gradle Wrapper uses the version pinned by the repository. on a first run it may download Gradle and project dependencies. allow that process to finish before deciding that the build is stuck.

the build includes the project's `validateWorldgen` task. this performs project-level checks on the Veilborn JSON resources and their internal references.

the generated mod JAR should be under:

```text
build\libs\
```

use the normal mod JAR, not a `*-sources.jar`, when testing the mod in Minecraft.

## run the data validator alone

when editing world-generation JSON, run:

```powershell
.\gradlew.bat validateWorldgen
```

this is faster than treating every data edit as a full release build. it checks structural consistency, not every runtime codec rule.

## before opening Minecraft

- confirm that the build completed successfully.
- use a Fabric instance matching Minecraft 26.3.
- use a test world, not a world you care about.
- back up any existing world before testing a mod build that changes dimension or world-generation data.
- keep the exact build output and game log if something fails.

## useful repository locations

- `README.md` — project overview and current direction.
- `DEVELOPMENT.md` — current prototype setup and in-game test notes.
- `build.gradle`, `gradle.properties`, `settings.gradle` — build configuration.
- `gradle/wrapper/` — Gradle Wrapper configuration.
- `src/main/java/` — Java source.
- `src/main/resources/` — Fabric metadata and data-driven resources.
- `docs/` — design and technical documentation.

## if setup fails

do not immediately upgrade or downgrade Java, Gradle, Loom, Loader or Minecraft. first capture the exact error, inspect the pinned versions, and identify which layer failed. see [troubleshooting](troubleshooting.md).
