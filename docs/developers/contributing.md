# contributing

thanks for helping with The Veilborn. this page explains how to make a contribution that can be understood, tested and maintained.

## before starting

read:

- [getting started](getting-started.md)
- [project architecture](project-architecture.md)
- [development workflow](development-workflow.md)
- [code conventions](code-conventions.md)

then check the current issues and recent commits so you do not duplicate active work.

## choose a focused task

good first contributions include:

- correcting a documented path or command after verifying it.
- improving a small piece of developer documentation.
- investigating a reproducible bug.
- making a focused resource correction.
- adding a small, testable improvement to an existing system.

large architecture changes, broad world-generation rewrites and new gameplay systems should be discussed before implementation.

## coordinate with the project owner

this is a developing project with evolving design decisions. before changing a shared system, agree on the goal, relevant files and expected behavior.

do not overwrite another contributor's work. communicate when you are editing a file that someone else may also be changing.

## contribution process

1. inspect the current branch and working tree.
2. read the relevant source and docs.
3. agree on the intended change.
4. make a focused edit.
5. run the relevant checks.
6. inspect the diff.
7. record the test result and limitations.
8. submit the work using the repository's agreed GitHub workflow.

whether work is submitted through a branch or directly depends on the task and the project owner's instructions. do not force-push or rewrite shared history without explicit agreement.

## world-generation contributions

world-generation changes should include reproducible evidence where possible:

- seed.
- coordinates.
- changed resource.
- old and new behavior.
- build and validator results.
- in-game screenshots or a clear observation.

do not claim a terrain change is successful based only on JSON parsing or a Gradle build.

## documentation contributions

documentation must match the current implementation. use exact paths and commands, preserve the style of the page being edited, and label plans as plans.

if you discover that an existing document is wrong, verify the source and correct the document rather than copying the inaccurate statement into a new page.

## review checklist

before handing over a contribution, confirm:

- [ ] the change has one clear purpose.
- [ ] unrelated files were not changed accidentally.
- [ ] no secrets or local machine configuration were added.
- [ ] relevant checks were run.
- [ ] test results are described accurately.
- [ ] documentation was updated where necessary.
- [ ] known limitations are visible.

## communication

if something is unclear, ask before guessing. a short question is cheaper than a large change based on the wrong assumption.
