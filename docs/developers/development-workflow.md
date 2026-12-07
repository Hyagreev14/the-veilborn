# development workflow

this page defines a repeatable way to make changes without losing track of what changed or why.

## 1. inspect before editing

start from the repository root:

```powershell
git status
git branch --show-current
git log -5 --oneline
```

read the relevant source and documentation before editing. search for existing implementations and references. do not create a second system because the first one was not immediately obvious.

## 2. define one change

write down the intended result in one or two sentences. identify:

- the files expected to change.
- the behavior that should change.
- what must remain unchanged.
- how the result will be checked.

keep unrelated cleanup out of a focused change unless it is required.

## 3. understand the current behavior

for a world-generation change, record the current resource values and the in-game behavior before changing them. if possible, keep the same seed and coordinates when comparing before and after results.

for Java changes, trace the relevant entrypoint, registration path and callers. do not assume a class is active just because it exists.

## 4. make a small edit

change one logical cause at a time. avoid changing several noise parameters, biome ranges and surface rules in one pass; if the result changes, that makes the cause difficult to identify.

keep naming consistent with nearby code and resources. preserve unrelated formatting.

## 5. validate

choose checks based on the files changed:

| change | minimum useful check |
|---|---|
| worldgen JSON | `.\gradlew.bat validateWorldgen` |
| Java or build configuration | `.\gradlew.bat build` |
| documentation only | inspect links, paths, commands and claims |
| in-game behavior | build, install in a test instance and reproduce the test |

a passing check only proves what that check actually tests. the worldgen validator does not replace Minecraft runtime validation or visual inspection.

## 6. inspect the diff

run:

```powershell
git diff --check
git diff
git status
```

look for accidental edits, generated files, debug leftovers, unrelated changes and secrets. never commit credentials, tokens, private keys or personal configuration.

## 7. commit with a useful message

a commit should describe one logical change. examples:

```text
worldgen: adjust island density profile
docs: explain biome authoring workflow
build: validate dimension resource references
```

avoid messages such as `stuff`, `update` or `fixed` because they do not explain the change later.

## 8. record the result

for a change with meaningful behavior, record:

- what changed.
- why it changed.
- which checks passed.
- what was observed in-game.
- what remains unresolved.

if a test failed, record the failure accurately. do not describe an untested change as working.

## collaboration rule

when more than one person is working on the repository, agree on ownership of files or tasks before editing. check the branch and working tree often. do not force-push over another person's work or overwrite changes you do not understand.
