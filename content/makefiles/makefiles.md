---
type: Concept
title: Makefiles
description: Notes on GNU Make, chapter by chapter — syntax, targets/recipes/dependencies, and timestamp-based rebuilds.
tags: [makefile, make, build-systems]
timestamp: 2026-12-03T00:00:00Z
---

## Contents

- [Chapter 1 — Basics](#chapter-1--basics)
  - [File name](#file-name)
  - [The three building blocks](#the-three-building-blocks)
  - [Tabs, not spaces](#tabs-not-spaces)
  - [Recipes are just shell commands](#recipes-are-just-shell-commands)
  - [Dry run: `make -n`](#dry-run-make--n)
  - [`-n` vs `--trace` vs `-n --trace`](#-n-vs---trace-vs--n---trace)
  - [Default target](#default-target)
- [Chapter 2 — Dependency-based rebuilds (timestamps)](#chapter-2--dependency-based-rebuilds-timestamps)
  - [Two kinds of targets](#two-kinds-of-targets)
  - [The rule: target timestamp vs. dependency timestamp](#the-rule-target-timestamp-vs-dependency-timestamp)
  - [Worked example](#worked-example)
  - [A small multi-target build: compile, link, run, clean](#a-small-multi-target-build-compile-link-run-clean)
  - [Gotcha: make only looks at the filename, not who created it](#gotcha-make-only-looks-at-the-filename-not-who-created-it)
  - [Summary table](#summary-table)
  - [Variables](#variables)
  - [Fixed: per-file object rules](#fixed-per-file-object-rules)
  - [Other ways to assign a variable (brief)](#other-ways-to-assign-a-variable-brief)
  - [Pattern rules — and a `%` gotcha](#pattern-rules--and-a--gotcha)
    - [`$<` vs `$^`](#-vs-)
  - [Built-in (internal) functions](#built-in-internal-functions)
  - [Fixing `clean` properly: `rm -f`](#fixing-clean-properly-rm--f)
  - [Debugging: `$(info ...)`](#debugging-info-)
  - [Running shell commands: `$(shell ...)`](#running-shell-commands-shell-)
  - [A few more tricks and nuances](#a-few-more-tricks-and-nuances)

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

### `-n` vs `--trace` vs `-n --trace`

A related but different flag is `--trace`, which answers *why* make decided to rebuild a target — which `--dry-run` alone doesn't tell you:

| Flag | Actually runs the recipe? | Shows the commands? | Shows *why* the target is being rebuilt (makefile:line + the dependency that changed)? |
|---|---|---|---|
| `make -n` | No (dry run) | Yes — just the preview | No |
| `make --trace` | **Yes** — real build | Yes, as they run | Yes — a trace line before each recipe |
| `make -n --trace` | No (dry run) | Yes — the preview | Yes — reasoning *and* preview, nothing actually executes |

Example, given `main.o: main.c` has gone stale:

```
$ make -n main.o
gcc -c main.c
```

```
$ make --trace main.o
Makefile:1: update target 'main.o' due to: main.c
gcc -c main.c
```
(this one actually compiles — `--trace` alone still builds for real, it just narrates the reasoning first)

```
$ make -n --trace main.o
Makefile:1: update target 'main.o' due to: main.c
gcc -c main.c
```
(nothing is actually built here — combines the dry run with the reasoning)

`-n --trace` together is the most useful combo for *understanding* a Makefile without touching the filesystem: you get both "what would run" and "why make thinks it needs to run it."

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
	gcc -c main.c
```
`make main.o` recompiles only when `main.c` is newer than the existing `main.o`.

> `gcc -c` means **compile only, don't link** — it just builds the object file (`main.o`) from the source, it doesn't try to produce a runnable executable. Plain `gcc main.c -o main.o` would compile *and* link in one step, which happens to also work here but is really building an executable (just named `main.o`), not a true object file — `-c` is the correct flag for this target.

### A small multi-target build: compile, link, run, clean
Targets can chain off each other — one target's output becomes the next target's dependency:

```makefile
main.o: main.c
	gcc -c main.c

main: main.o
	gcc main.o -o main

run: main
	./main

clean:
	rm main main.o
```

- `make main.o` — compiles `main.c` → `main.o` (object file only, no linking — see `gcc -c` above).
- `make main` — depends on `main.o`; links it into the executable `main` (`gcc main.o -o main`). If `main.o` is stale, plain `make main` rebuilds it first automatically, since `main.o`'s own rule is defined.
- `make run` — depends on `main`; builds it if needed, then executes `./main`.
- `make clean` — a label target, no dependencies, meant to remove build output. **Fixed** to `rm main main.o` — removing both the final executable and the intermediate object file, matching what this Makefile actually produces (see the bug below).

```mermaid
flowchart LR
    C["main.c"] -->|"gcc -c"| O["main.o"]
    O -->|"gcc ... -o main"| B["main (executable)"]
    B -->|"./main"| RunTarget["make run"]
```

**Bug hiding in plain sight:** `clean`'s recipe still says `rm a.out` — left over from an earlier version of the Makefile where the executable actually was named `a.out`. Once the executable became `main` instead, `clean` was never updated to match:

```
$ make clean
rm a.out
rm: cannot remove 'a.out': No such file or directory
make: *** [Makefile:11: clean] Error 1
```

Lesson: when a recipe's shell command fails (nonzero exit code — here `rm` exits 1 because the file doesn't exist), **make stops and reports the error** (`Error 1`), it doesn't silently continue. And make doesn't validate that a recipe's commands make sense for the current state of the Makefile — it has no way of knowing `clean` should match whatever the other rules actually build; that's on the author to keep in sync. Fixed version, cleaning up everything this Makefile produces:

```
$ make clean
rm main main.o
$ make run
gcc -c main.c
gcc main.o -o main
./main
Hello, World!
```

`make run` alone rebuilds the whole chain — `main.o` from `main.c`, then `main` from `main.o`, then runs it — since `run`'s dependency (`main`) is missing after `clean`, and `main`'s own dependency (`main.o`) is missing too, so make walks the dependency graph back until it finds something it can build from what's on disk.

`make -n` (the dry run from Chapter 1) confirms this — it previews the *entire* chain for a chained target, not just that target's own recipe:
```
$ make -n run
gcc -c main.c
gcc main.o -o main
./main
```

### Gotcha: make only looks at the filename, not who created it
Make doesn't track *how* a target file came to exist. If you manually create a file with the same name as a target (`touch b.txt` yourself, never via `make`), make still sees a file called `b.txt` on disk and compares timestamps as usual — it may report `'b.txt' is up to date.` even though `make` never built it.

> This is also *why* `.PHONY` targets exist (a later chapter, probably) — make can't otherwise tell "a target that's genuinely a file" apart from "a label I always want to rerun" unless told explicitly.

### Summary table

| Target file exists? | Any dependency newer than target? | Result |
|---|---|---|
| No | — | Recipe runs (nothing to compare) |
| Yes | Yes | Recipe runs (target is stale) |
| Yes | No | Skipped — `'target' is up to date.` |

### Variables

Once a project has more than one source file, hardcoding filenames in every recipe gets repetitive. Makefiles support variables for exactly this.

Multi-file example — a build split across `main.c` and `msg.c`:

```c
/* msg.c */
const char msg[] = "Hello, world!\n";
```
```c
/* main.c */
#include <stdio.h>

extern const char msg[];

int main() {
    printf("%s", msg);
    return 0;
}
```

> `extern const char msg[];` tells the compiler "this exists somewhere else, trust me" — `main.c` doesn't define `msg`, it's defined in `msg.c`; the two object files get stitched together at **link** time (not compile time), which is why they both need to be passed to `gcc` for the final build to succeed.

```mermaid
flowchart LR
    MC["main.c"] --> MO["main.o"]
    SC["msg.c"] --> SO["msg.o"]
    MO --> B["main"]
    SO --> B
```

Makefile using a variable to avoid repeating the file list:

```makefile
C_FILES = main.c msg.c

main: $(C_FILES)
	gcc $(C_FILES) -o main

run: main
	./main

clean:
	rm main main.o
```

- `C_FILES = main.c msg.c` — defines a variable named `C_FILES` holding the string `main.c msg.c`.
- `$(C_FILES)` — **references** the variable; make substitutes it with `main.c msg.c` wherever it appears (in the dependency list *and* in the recipe). Parentheses are conventional; `${C_FILES}` works identically.
- Changing the file list later means editing one line (`C_FILES = ...`) instead of every target/recipe that mentions those files.

> Nitpick carried over from the single-file version: `gcc $(C_FILES) -o main` compiles *and* links both sources directly into `main` in one step — it doesn't produce a standalone `main.o` this time (compiling multiple sources together doesn't leave per-file `.o` files behind unless you ask for them with separate `-c` steps per file). So `clean`'s `rm main main.o` is now slightly stale again — there's no `main.o` to remove here, only `main`. The lesson from before still applies: make won't catch this kind of drift for you.

### Fixed: per-file object rules

Going back to explicit per-source rules (one target per `.o` file, each compiled with `gcc -c`) keeps real, individual object files around on disk — so `clean` can legitimately remove all of them:

```makefile
main: main.o msg.o
	gcc main.o msg.o -o main

main.o: main.c
	gcc -c main.c

msg.o: msg.c
	gcc -c msg.c

run: main
	./main

clean:
	rm main main.o msg.o
```

```
$ make run
gcc -c main.c
gcc -c msg.c
gcc main.o msg.o -o main
./main
Hello, world!
```

- `main.o` and `msg.o` each get their own rule — editing only `msg.c` later would only trigger a rebuild of `msg.o`, not a full recompile of `main.c` too. That's the real payoff of per-file object rules over one big multi-file `gcc` call: incremental builds that only redo the work that actually changed.
- `clean`'s `rm main main.o msg.o` is accurate again, because this version of the Makefile genuinely produces all three files.

### Other ways to assign a variable (brief)

| Form | Meaning |
|---|---|
| `VAR = value` | Recursively expanded — re-evaluated every time `$(VAR)` is used (lazy; can reference variables defined *later* in the file). |
| `VAR := value` | Simply expanded — evaluated once, immediately, at the point of assignment (like a normal variable in most languages; avoids surprises/slowdowns from re-evaluation). |
| `VAR ?= value` | Conditional assignment — only sets `VAR` if it isn't already defined (e.g. not already set via the environment or `make VAR=...`). |
| `VAR += value` | Append — adds `value` onto the end of `VAR`'s existing contents. |
| `make VAR=value` | Override from the command line — sets/overrides `VAR` for that invocation without touching the file. |

There are also **automatic variables** (a.k.a. **internal variables**) make fills in for you inside a recipe, most commonly `$@` (the target's name), `$<` (the first dependency), and `$^` (all dependencies) — these pair with user variables like `$(C_FILES)` but aren't assigned by hand.

### Pattern rules — and a `%` gotcha

Separate `main.o: main.c` / `msg.o: msg.c` rules still repeat the same recipe for every file. A **pattern rule** collapses them into one, using `%` as a wildcard stem that must match on both sides:

```makefile
OBJ_FILES = main.o msg.o

main: $(OBJ_FILES)
	gcc $(OBJ_FILES) -o main

%.o: %.c
	gcc -c %.c

run: main
	./main

clean:
	rm main main.o msg.o
```

Looks reasonable, but fails:
```
$ make run
gcc -c %.c
cc1: fatal error: %.c: No such file or directory
compilation terminated.
make: *** [Makefile:7: main.o] Error 1
```

**Why:** `%` is a wildcard only in the **target/dependency** position (`%.o: %.c` — match any `.o` against the `.c` with the same stem). Inside the recipe body, `%.c` is just the three literal characters `%`, `.`, `c` — make does **not** substitute the matched stem there. `gcc` dutifully tries to compile a file that's actually named `%.c`, which doesn't exist.

The fix is exactly what the automatic variables above are for. Here, `$^` (all dependencies — just the one matched `.c` file in this rule):

```makefile
%.o: %.c
	gcc -c $^
```

```
$ make run
gcc -c main.c
gcc -c msg.c
gcc main.o msg.o -o main
./main
Hello, world!
```

Note there's no `-o` needed here — `gcc -c` already infers the output name from the input (`main.c` → `main.o`) — so `$^` alone is enough. (`$<`, the *first* dependency only, would work identically in this particular rule, since there's only one dependency per match; `$^` is the more general habit for rules that might have several.)

#### `$<` vs `$^`

| | Means | In `%.o: %.c` | In `main: main.o msg.o` |
|---|---|---|---|
| `$<` | **First** dependency only | the one `.c` file (fine — only one dependency) | just `main.o` — `msg.o` silently dropped |
| `$^` | **All** dependencies, space-separated | same as `$<` here (only one dependency) | `main.o msg.o` — both included |

They're interchangeable only when a rule has exactly one dependency, like the pattern rule above. For the `main` target — `gcc $^ -o main` → `gcc main.o msg.o -o main` — `$^` is required; `$<` silently drops `msg.o` from the link entirely.

Confirmed by actually swapping it in — `main: $(OBJ_FILES)` with `gcc $< -o main` instead of `gcc $^ -o main`:

```
$ make -n run
gcc -c main.c
gcc -c msg.c
gcc main.o -o main
```

`msg.o` never makes it onto the `gcc` command line. Linking fails — `main.c` calls `msg`, but `msg.o` (where `msg` is actually defined) was never passed to the linker:

```
$ make run
gcc -c main.c
gcc -c msg.c
gcc main.o -o main
/usr/bin/ld: main.o: in function `main':
main.c:(.text+0xb): undefined reference to `msg'
collect2: error: ld returned 1 exit status
make: *** [Makefile:4: main] Error 1
```

Make itself raised no error — the Makefile is syntactically fine, `$<` is perfectly valid there — it's the *linker* that catches the missing symbol, because a file it needed was never even compiled into the final link command.

**`$@`** — the third common automatic variable — always means **the target of the current rule**. Instead of hardcoding the target name in the recipe (`gcc $^ -o main`), write it as `gcc $^ -o $@`: make substitutes `$@` with `main` because `main` is the target this rule is building. This matters more once a rule is reused for multiple targets (like the `%.o: %.c` pattern rule) — `$@` is what lets the recipe say "whatever target is currently being built" instead of one fixed name.

### Built-in (internal) functions

Besides variables, make ships a set of built-in **functions** — short expressions of the form `$(function-name arguments)` (comma-separated arguments) that transform text, most often applied to a variable's value.

**String manipulation**
- `$(subst from,to,text)` — replace every occurrence of `from` with `to` in `text`.
- `$(patsubst pattern,replacement,text)` — pattern-based replace, using `%` as a wildcard (same idea as the pattern rules above, but usable anywhere, not just in a rule header).
- `$(strip text)` — trim leading/trailing whitespace and collapse repeated internal whitespace to single spaces.
- `$(filter pattern...,text)` / `$(filter-out pattern...,text)` — keep (or drop) only the words in `text` matching one of the given patterns.
- `$(sort list)` — sort words alphabetically, dropping duplicates as a side effect.

**Filenames**
- `$(dir names...)` / `$(notdir names...)` — the directory part of each name, or the filename with the directory stripped.
- `$(basename names...)` — strip the suffix (e.g. `main.c` → `main`).
- `$(addprefix prefix,names...)` / `$(addsuffix suffix,names...)` — add a prefix/suffix to every word.
- `$(wildcard pattern)` — expand a shell-style glob against the real filesystem (e.g. `$(wildcard *.c)` → every `.c` file actually present).

**Tying it to the running example** — `C_FILES` and `OBJ_FILES` have been maintained as two separate hand-written lists so far, which can drift out of sync. `$(patsubst ...)` derives one from the other instead:

```makefile
C_FILES = main.c msg.c
OBJ_FILES = $(patsubst %.c,%.o,$(C_FILES))
```
`$(patsubst %.c,%.o,$(C_FILES))` takes `main.c msg.c` and swaps every `.c` for `.o`, producing `main.o msg.o` — automatically, so adding a new source only means editing `C_FILES`.

Combined with `$(wildcard ...)`, even `C_FILES` stops being hand-maintained — it's discovered from whatever `.c` files exist:
```makefile
C_FILES = $(wildcard *.c)
OBJ_FILES = $(patsubst %.c,%.o,$(C_FILES))
```

This is the payoff of pattern rules: one rule now builds *any* `.o` from its matching `.c`, and automatic variables (`$^`, `$<`, `$@`) are the only way to refer to "whichever file matched this time" inside the recipe — `%` itself can't be used there.

**Shorthand: substitution references.** `$(VAR:pattern=replacement)` is sugar for the common case of `$(patsubst pattern,replacement,$(VAR))` — same result, less typing:

```makefile
SRC = main.c msg.c
OBJ_FILES = $(SRC:%.c=%.o)
```
`$(SRC:%.c=%.o)` is exactly equivalent to `$(patsubst %.c,%.o,$(SRC))`. Reach for whichever reads clearer in context — `patsubst` for anything beyond a plain suffix swap (it also works mid-string via `$(subst)`-style patterns), the `:pattern=replacement` form when it's just "change this suffix to that suffix."

### Fixing `clean` properly: `rm -f`

Back in the earlier `clean` example, running `make clean` twice in a row — or on an already-clean tree — failed outright:
```
rm: cannot remove 'a.out': No such file or directory
make: *** [Makefile:11: clean] Error 1
```
That's `rm`'s own exit code tripping up make (recall: make stops on any nonzero exit code from a recipe command). The standard fix is the `-f` ("force") flag to `rm`, which **silently does nothing if the file isn't there**, instead of erroring:

```makefile
clean:
	rm -f main $(OBJ_FILES)
```

Now `make clean` is safe to run any number of times in a row, clean tree or not — exactly the idempotence you'd want from a target whose whole job is "make sure this stuff is gone."

### Debugging: `$(info ...)`

`$(info text)` prints `text` to the terminal while make is parsing the Makefile — useful for checking what a variable actually expanded to, without needing a recipe or running any build step:

```makefile
$(info $(SRC) $(OBJ_FILES))
```
Placed anywhere at the top level of the Makefile (outside a recipe), this prints the current values of `SRC` and `OBJ_FILES` the moment make reads that line — e.g. `main.c msg.c main.o msg.o` — handy for sanity-checking a `patsubst`/`wildcard`/substitution-reference expression actually produced what you expected, before trusting it inside a real target.

### Running shell commands: `$(shell ...)`

`$(shell command)` runs `command` through the shell and expands to whatever it printed to stdout (newlines collapsed to spaces, so the result reads as a plain word list, same shape as `$(wildcard ...)`'s output):

```makefile
SRC = $(shell find -iname "*.c")
OBJ_FILES = $(patsubst %.c,%.o,$(SRC))
```

Here `find -iname "*.c"` discovers source files the same way `$(wildcard *.c)` would, but via an arbitrary external command instead of make's own built-in glob — useful whenever the discovery logic needs something `$(wildcard)` can't express (recursive search into subdirectories, case-insensitive matching as shown here, filtering by some other shell-side condition, etc.). `$(wildcard ...)` stays the simpler/cheaper choice for a plain flat-directory glob; reach for `$(shell ...)` once you need real shell logic to produce the list.

**Why bother at all:** this is the actual payoff of discovering `SRC` instead of hand-listing it. With `SRC = main.c msg.c` written literally, renaming `msg.c` to `welcome.c` (or adding/removing a source file) means also going back and editing that line in the Makefile — easy to forget, and then the build silently keeps compiling a file that no longer exists or ignores a new one. With `SRC = $(shell find -iname "*.c")`, `SRC` is re-derived from whatever `.c` files are actually sitting in the directory every time make runs — rename, add, or delete a file, and the Makefile needs **zero changes**; `SRC`, `OBJ_FILES`, and every rule built from them just pick up the new reality automatically.

### A few more tricks and nuances

Odds and ends that round out everything above:

- **`@` — silence a recipe line.** By default make echoes each command before running it. Prefixing a line with `@` suppresses that echo, so only the command's own output shows:
  ```makefile
  run: main
  	@echo "Running..."
  	./main
  ```
  prints `Running...` and the program's output, not the literal `echo "Running..."` line first.

- **`-` — ignore a line's failure.** Prefixing a recipe line with `-` tells make to keep going even if that command exits nonzero, instead of stopping with `Error N`. (`rm -f` already avoids this for "file missing" specifically; `-` is the general-purpose version for any command you want to allow to fail.)

- **`.PHONY` — declare "always run, never a file" targets explicitly.** Targets like `clean` and `run` were called "label targets" earlier — they don't build a file by that name. Declaring them `.PHONY` tells make this outright, so it never skips them just because a same-named file happens to exist, and never does a timestamp check on them:
  ```makefile
  .PHONY: clean run
  ```

- **`.DEFAULT_GOAL` — pick the default target explicitly**, instead of relying on "whichever target happens to be written first":
  ```makefile
  .DEFAULT_GOAL := run
  ```

- **One rule, multiple targets** — `a b: dep` gives both `a` and `b` the same recipe.

- **`#` starts a comment** — same as shell syntax.

- **`\` continues a line** — useful for a long dependency list or a multi-step shell command that's easier to read split across lines.

- **Parallel builds: `make -j4`** — runs up to 4 independent recipes at once, instead of one at a time. Safe as long as targets that must run in order actually declare that dependency; make won't infer an ordering you didn't write down.

- **Environment variables are already make variables.** `$(HOME)`, `$(PATH)`, etc. work without declaring them — make imports the shell environment automatically.

- **`include other.mk`** — splits a Makefile across multiple files, pulling another file's contents in as if it were written inline.
