# adding features

this page describes a practical path from a feature idea to a maintainable implementation.

## 1. define the player-facing purpose

write down what the feature should let a player experience. for The Veilborn, a feature should support the dimension's identity: exploration, wonder, unease, unusual environmental rules or discovery.

avoid beginning with a class name or a pile of JSON. begin with the behavior and why it belongs.

## 2. check the existing project

search the repository for related code, resources and documentation. identify whether the feature is:

- already implemented.
- partially implemented.
- documented as a design goal.
- only an idea.
- blocked by another system.

do not create duplicate registration or resource structures because an existing one was missed.

## 3. choose the correct layer

decide where the feature belongs:

| feature type | likely project area |
|---|---|
| data-driven dimension or biome configuration | resource JSON |
| noise and density behavior | world-generation resources |
| initialization or runtime behavior | Java source |
| dependency or compilation behavior | Gradle configuration |
| player experience and lore | design documentation |
| developer setup and repeatable procedure | developer documentation |

this is a guide, not a substitute for checking Minecraft and Fabric APIs for the target version.

## 4. split the feature into testable parts

large features should be divided into small milestones. each milestone should have a clear expected result and a way to test it.

for example, a new world-generation feature might need separate work for resource definition, registration/reference wiring, build validation and in-game inspection.

## 5. implement the smallest useful version

avoid building a large framework before the first version has demonstrated a need for it. use existing Minecraft systems when they are sufficient. add custom Java behavior only when the data-driven system cannot reasonably express the required behavior.

## 6. test the feature

write down the expected result before testing. run the relevant validator and build. then test in Minecraft when the feature affects runtime behavior.

record what was not tested. do not let a passing unit or build check imply that the entire player experience is complete.

## 7. update documentation

update the technical documentation when implementation details change. update design documentation when the intended player experience changes. update this handbook when the development workflow itself changes.

## 8. finish with a reviewable change

inspect the diff, remove accidental files and temporary debugging code, and use a commit message that describes the change. keep unrelated features out of the same commit where practical.

## feature decision record

for a substantial feature, preserve a short record:

```text
feature:
player-facing purpose:
implementation layer:
source files:
dependencies:
expected behavior:
validation:
in-game test:
known limitations:
```

this is especially useful when another developer joins later or when the project is resumed after a long break.
