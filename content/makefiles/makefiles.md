---
type: Concept
title: Makefiles
description: Notes on GNU Make, chapter by chapter — syntax, targets/recipes/dependencies, and timestamp-based rebuilds.
tags: [makefile, make, build-systems]
timestamp: 2026-12-03T00:00:00Z
---

## Chapter 1 — Basics

### File name
The file **must** be named `Makefile` (capital M) — `make` looks for this name by default. Without it, `make` won't find anything to run.

### The three building blocks
A Makefile is built from **targets**, **recipes**, and **dependencies**:

```makefile
target: dependency1 dependency2
	recipe-command-1
	recipe-command-2
```

```mermaid
flowchart LR
    T["Target\n(name of the thing to build/run)"] -->|"depends on"| D["Dependencies\n(other targets or files)"]
    T -->|"runs"| R["Recipe\n(shell commands)"]
```

- **Target** — the name you invoke (`make <target>`); often the file a rule produces, but can just be an action label.
- **Dependencies** — targets/files that must exist (or be up to date) before this target's recipe runs.
- **Recipe** — the shell commands executed to build the target.

### Tabs, not spaces
Recipe lines **must** be indented with a literal tab character. Spaces produce an error:

```
$ make
Makefile:2: *** missing separator.  Stop.
```

### Recipes are just shell commands
Any shell command works inside a recipe — `touch`, `cat`, `ls`, etc.:

```makefile
greet:
	touch hello.txt
	echo "hello" > hello.txt
	cat hello.txt
```

### Dry run: `make -n`
`make -n` prints the commands `make` *would* run, without executing them — useful for sanity-checking a target before actually running it:

```
$ make -n greet
touch hello.txt
echo "hello" > hello.txt
cat hello.txt
```

### Default target
Running plain `make` (no target name) executes the **first target defined in the file** — not necessarily one named `all` or `default`, just whichever appears first.

## Chapter 2 — Dependency-based rebuilds (timestamps)

### Two kinds of targets
1. **File targets** — the target name *is* a file that gets created/updated (e.g. `b.txt`, `main.o`). Make compares file timestamps to decide whether to rebuild.
2. **Label targets** — the target name has no corresponding file (e.g. `abc`, `xyz` from Chapter 1). Make has nothing to compare, so the recipe reruns every single time, unconditionally.

### The rule: target timestamp vs. dependency timestamp
```makefile
target: dependency
	recipe
```

- **Target file doesn't exist** → nothing to compare → recipe runs.
- **Target exists, but a dependency is newer** (changed after the target was last built) → recipe runs.
- **Target exists and is newer than (or as new as) every dependency** → recipe is skipped:
  ```
  make: 'target' is up to date.
  ```

```mermaid
flowchart TD
    Start["make <target>"] --> Exists{"Does <target> file exist?"}
    Exists -->|"no"| Run["Run recipe"]
    Exists -->|"yes"| Cmp{"Is any dependency newer\nthan the target?"}
    Cmp -->|"yes, something changed"| Run
    Cmp -->|"no"| Skip["Skip —\n'<target>' is up to date."]
```

### Worked example
```makefile
b.txt: a.txt
	cat a.txt > b.txt
```

- `make b.txt` (first time) — `a.txt` exists, `b.txt` doesn't → runs `cat a.txt > b.txt`.
- `make b.txt` again, nothing changed → `b.txt` is newer than `a.txt` → `make: 'b.txt' is up to date.`
- Edit `a.txt` (now newer than `b.txt`) → `make b.txt` reruns the recipe and refreshes `b.txt`.

This is exactly the use case make was built for — e.g. only recompiling a `.o` file when its source changed:
```makefile
main.o: main.c
	gcc main.c -o main.o
```
`make main.o` recompiles only when `main.c` is newer than the existing `main.o`.

### Gotcha: make only looks at the filename, not who created it
Make doesn't track *how* a target file came to exist. If you manually create a file with the same name as a target (`touch b.txt` yourself, never via `make`), make still sees a file called `b.txt` on disk and compares timestamps as usual — it may report `'b.txt' is up to date.` even though `make` never built it.

> This is also *why* `.PHONY` targets exist (a later chapter, probably) — make can't otherwise tell "a target that's genuinely a file" apart from "a label I always want to rerun" unless told explicitly.

### Summary table

| Target file exists? | Any dependency newer than target? | Result |
|---|---|---|
| No | — | Recipe runs (nothing to compare) |
| Yes | Yes | Recipe runs (target is stale) |
| Yes | No | Skipped — `'target' is up to date.` |
