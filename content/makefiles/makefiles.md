---
type: Concept
title: Makefiles
description: Notes on GNU Make, chapter by chapter — syntax, targets/recipes/dependencies, timestamp-based rebuilds, a multi-directory sample project, and modularizing a Makefile with include.
tags: [makefile, make, build-systems]
timestamp: 2027-01-01T00:00:00Z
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
- [Chapter 3 — Sample project](#chapter-3--sample-project)
  - [Organising the source code](#organising-the-source-code)
    - [Directory layout](#directory-layout)
    - [`main.c`](#mainc)
    - [`msg.c`](#msgc)
    - [`magic.h`](#magich)
    - [Convention: the `all` target](#convention-the-all-target)
    - [Gotcha: nested directories break `%.o: %.c` without `-o $@`](#gotcha-nested-directories-break-o-c-without--o-)
    - [Confirming the fix, and `run` retired in favor of `all`](#confirming-the-fix-and-run-retired-in-favor-of-all)
  - [Discovering the header paths](#discovering-the-header-paths)
  - [A target doesn't need a recipe](#a-target-doesnt-need-a-recipe)
- [Chapter 4 — Modularizing the Makefile](#chapter-4--modularizing-the-makefile)
  - [A makefile doesn't have to be named `Makefile`](#a-makefile-doesnt-have-to-be-named-makefile)
  - [Including a file from a subdirectory](#including-a-file-from-a-subdirectory)
  - [Variables inside an included file behave exactly as if written inline](#variables-inside-an-included-file-behave-exactly-as-if-written-inline)
  - [A real-world use for `=` vs `?=`: naming the compiler](#a-real-world-use-for--vs--naming-the-compiler)
  - [Multi-line variables (macros) with `define` ... `endef`](#multi-line-variables-macros-with-define--endef)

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

## Chapter 3 — Sample project

A larger, more realistic build applying everything from Chapters 1–2 — this time with source files spread across subdirectories instead of sitting flat next to the Makefile, so the earlier `SRC`/`OBJ_FILES`/pattern-rule approach has to adapt to real paths like `src/msg/msg.c`.

### Organising the source code

#### Directory layout

```mermaid
graph TD
    root["root/"] --> include["include/"]
    root --> src["src/"]
    root --> Makefile["Makefile"]
    include --> magic["magic/"]
    magic --> magich["magic.h"]
    src --> msg["msg/"]
    src --> mainc["main.c"]
    msg --> msgc["msg.c"]
```

- `include/magic/magic.h` — a header, kept outside `src/` the way a project typically separates its public interface from its implementation.
- `src/main.c` — the entry point.
- `src/msg/msg.c` — a source file one level deeper than `main.c`, to exercise the Makefile's auto-discovery across nested directories.

#### `main.c`

```c
#include <stdio.h>

extern const char msg[];

int main() {
    printf("%s", msg);
    return 0;
}
```

`extern const char msg[];` declares that `msg` is defined *somewhere else* (in `msg.c`) — `main.c` only needs to know it exists and its type to compile; the linker resolves the actual address when it stitches `main.o` and `msg.o` together, the same cross-file link relationship as the `main.c`/`msg.c` pair from Chapter 2, just relocated into `src/` and `src/msg/`.

#### `msg.c`

```c
const char msg[] = "Hello, world\n";
```

The actual definition `extern` in `main.c` was pointing at — this is what gives `msg` its storage and value. Linking `main.o` against `msg.o` resolves the reference and the program prints `Hello, world`.

#### `magic.h`

```c
#define MAGIC_NUMBER 42
```

A header living in `include/magic/`, outside `src/` — a constant meant to be `#include`d by any `.c` file that needs it. Unlike `msg`, this doesn't need linking: `#define` is handled entirely by the preprocessor, substituting `MAGIC_NUMBER` with `42` as plain text before compilation even starts. Because this header sits in its own `include/` directory rather than next to the `.c` files, the compiler needs to be told where to look for it — the Makefile will need an include path (`gcc -I include ...`) once some `.c` file actually `#include`s `magic/magic.h`.

#### Convention: the `all` target

Real-world Makefiles conventionally name their "build the executable" target `all`, and place it as the **first** target in the file so it's the default (recall from Chapter 1: make runs whichever target appears first when none is named on the command line):

```makefile
all: main

main: $(OBJ_FILES)
	gcc $^ -o $@
```

`all` is usually phony (declared via `.PHONY: all`) and often depends on more than one thing in a bigger project — multiple executables, docs, etc. — so `make` with no arguments builds "everything" by convention, rather than relying on whichever real target happened to be written first.

#### Gotcha: nested directories break `%.o: %.c` without `-o $@`

With sources spread across `src/` and `src/msg/`, `$(shell find -iname "*.c")` now discovers `./src/main.c` and `./src/msg/msg.c`, so `OBJ_FILES` becomes `./src/main.o ./src/msg/msg.o` — paths with a directory component, not bare filenames like in the earlier flat-layout chapters. The pattern rule that worked fine before:

```makefile
%.o: %.c
	gcc -c $^
```

now silently builds the *wrong* file. `make all` runs, `.o` files really do get created — but the linker then fails:

```
$ make
gcc -c src/msg/msg.c
gcc -c src/main.c
gcc src/msg/msg.o src/main.o -o main
/usr/bin/ld: cannot find src/msg/msg.o: No such file or directory
/usr/bin/ld: cannot find src/main.o: No such file or directory
collect2: error: ld returned 1 exit status
make: *** [Makefile:10: main] Error 1
```

`tree` after the failed build shows why: `main.o` and `msg.o` landed in the **project root**, not in `src/` or `src/msg/` where the link step expects them:

```
.
├── include/magic/magic.h
├── main.o          ← should be src/main.o
├── Makefile
├── msg.o           ← should be src/msg/msg.o
├── README.md
└── src/
    ├── main.c
    └── msg/msg.c
```

The cause: `gcc -c src/msg/msg.c` with no explicit `-o` doesn't write `msg.o` next to the source file — it strips the directory part of the input name and writes the object file into the **current working directory** using just the basename. That's invisible in a flat layout (where "current directory" and "the file's directory" are the same thing), which is exactly why this bug only shows up once sources move into subdirectories.

The fix is to force the output path explicitly with `$@` (the pattern rule's matched target), so the `.o` file always lands exactly where `OBJ_FILES`/the link step expects it:

```makefile
%.o: %.c
	gcc -c $^ -o $@
```

`$@` here expands to the specific target make is building for that invocation (`src/main.o`, `src/msg/msg.o`, ...), so each object file is written to the same path its corresponding `.c` file lives under.

#### Confirming the fix, and `run` retired in favor of `all`

With the project now driven by `all` (Chapter 3's convention target) instead of a separate `run`, trying the old habit fails outright:

```
$ make run
make: *** No rule to make target 'run'. Stop.
```

`all` has taken over both jobs — build *and* execute — so there's no longer a standalone `run` target to call. A dry run against the default target (`make -n`, no target given) confirms the `-o $@` fix is working: every `.o` file now lands exactly where the link step expects it, with its subdirectory intact:

```
$ make -n
./src/msg/msg.c ./src/main.c  ./src/msg/msg.o ./src/main.o
gcc -c src/msg/msg.c -o src/msg/msg.o
gcc -c src/main.c -o src/main.o
gcc src/msg/msg.o src/main.o -o main
./main
```

Compare this to the broken version earlier in this chapter — there, the recipe lines never mentioned a destination path at all (`gcc -c src/msg/msg.c`), which is exactly what let the object files drift into the wrong directory. After the fix, running `rm *.o` from the project root cleans up only the stray, wrongly-placed object files left over from before the fix — the real ones live under `src/` and `src/msg/` now, untouched by that command.

(`run` makes a comeback later in this chapter, split back out from `all` — see "[A target doesn't need a recipe](#a-target-doesnt-need-a-recipe)".)

### Discovering the header paths

`main.c` now actually uses `magic.h`:

```c
#include "magic.h"
#include <stdio.h>
```

Building fails:

```
$ make
./src/msg/msg.c ./src/main.c  ./src/msg/msg.o ./src/main.o
gcc -c src/msg/msg.c -o src/msg/msg.o
gcc -c src/main.c -o src/main.o
src/main.c:1:10: fatal error: magic.h: No such file or directory
    1 | #include "magic.h"
      |          ^~~~~~~~~
compilation terminated.
make: *** [Makefile:13: src/main.o] Error 1
```

The quoted form `#include "magic.h"` tells the preprocessor to look first in the directory of the file doing the including (`src/`), then fall back to the compiler's normal search paths — neither of which is `include/magic/`, where `magic.h` actually lives. Nothing in the Makefile currently tells `gcc` about that directory, so the lookup fails. (Had this been `#include <magic.h>` instead, the angle-bracket form skips the including-file's own directory entirely and goes straight to the system/compiler search paths — it would fail here too, for the same underlying reason: `include/magic/` isn't on gcc's search path by default.) Fixing this needs an explicit `-I` flag telling `gcc` where to look.

Fixed, with `main.c` switched to `#include <magic.h>` and `-I./include/magic` added to the compile recipe:

```makefile
%.o: %.c
	gcc -I./include/magic -c $^ -o $@
```

```
$ make
gcc -I./include/magic  -c src/msg/msg.c -o src/msg/msg.o
gcc -I./include/magic  -c src/main.c -o src/main.o
gcc src/msg/msg.o src/main.o -o main
./main
Hello, world!
The magic number is: 42
```

`-I./include/magic` adds that directory to gcc's header search path, so `#include <magic.h>` resolves regardless of which `.c` file (or which subdirectory it lives in) does the including — unlike the quoted form, this doesn't depend on the including file's own location at all. `make clean` still works unchanged, since it only ever dealt with `.o`/executable paths, never header search paths.

A second header directory, `include/magic2/magic2.h`, shows why hardcoding a single `-I` flag into the recipe doesn't scale — each new header directory would mean editing the recipe line again. Instead, collect every `-I` flag into one variable and reference that variable from the recipe:

```makefile
INCLUDE = -I./include/magic -I./include/magic2

%.o: %.c
	gcc $(INCLUDE) -c $^ -o $@
```

```
$ make
gcc -I./include/magic -I./include/magic2 -c src/msg/msg.c -o src/msg/msg.o
gcc -I./include/magic -I./include/magic2 -c src/main.c -o src/main.o
gcc src/msg/msg.o src/main.o -o main
./main
Hello, world!
The magic number is: 42
The magic 2 number is: 84
```

Adding a third include directory later is then a one-line change to `INCLUDE`, not a hunt through every recipe that compiles a `.c` file — the same pattern as `OBJ_FILES` earlier: push the growing, repetitive part into a variable, keep the recipe itself stable.

Even that one-line change is still manual, though — same drift risk as hand-listing `SRC` back in Chapter 2. The fix is the same too: derive `INCLUDE` with `$(shell ...)` instead of writing it out by hand.

```
$ find -iname "*.h" -exec dirname {} \; | sed 's/^./-I./g' | xargs
-I./include/magic -I./include/magic2
```

Piece by piece:

- **`find -iname "*.h" -exec dirname {} \;`** — find every header file in the tree (case-insensitive `*.h`), then for each match (`{}`) run `dirname` on it via `-exec ... \;`. `dirname` strips the filename and prints just the containing directory, so `./include/magic/magic.h` becomes `./include/magic`.
- **`sed 's/^./-I./g'`** — `sed` (**s**tream **ed**itor) processes text line by line, applying an edit command to each line as it streams through. `s/pattern/replacement/` is sed's substitute command: find `pattern`, swap it for `replacement`. Here the pattern is `^.` — "the first character of the line" (`^` anchors to the start, `.` matches exactly one character) — which, for a relative path like `./include/magic`, is the leading `.`. Replacing that single character with `-I.` reconstructs the `.` as part of the replacement while adding `-I` in front of it, turning `./include/magic` into `-I./include/magic`. (The `g` — "global", replace every match on the line — is a no-op here, since the `^` anchor only ever matches once per line; it's included out of habit more than necessity.)
- **`xargs`** — reads the (newline-separated) lines coming from `sed` and re-emits them as a single space-separated line of arguments, collapsing the multi-line output from `find`/`dirname`/`sed` into the flat word-list shape `$(shell ...)` expects — same job `$(shell find -iname "*.c")` already relies on implicitly for `SRC`.

Wired into the Makefile:

```makefile
INCLUDE = $(shell find -iname "*.h" -exec dirname {} \; | sed 's/^./-I./g' | xargs)
```

```
$ make
./src/msg/msg.c ./src/main.c  ./src/msg/msg.o ./src/main.o -I./include/magic -I./include/magic2
gcc -I./include/magic -I./include/magic2 -c src/msg/msg.c -o src/msg/msg.o
gcc -I./include/magic -I./include/magic2 -c src/main.c -o src/main.o
gcc src/msg/msg.o src/main.o -o main
./main
Hello, world!
The magic number is: 42
The magic 2 number is: 84
```

Now a third header directory needs **zero** Makefile edits — `INCLUDE` re-derives itself from whatever directories actually contain a `.h` file, the same auto-discovery payoff `SRC` already gave for `.c` files back in Chapter 2.

### A target doesn't need a recipe

The Makefile reshuffles once more — `run` comes back, but `all` stays as the default/aggregator target, now with no recipe of its own at all:

```makefile
all: main

run: all
	./main

main: $(OBJ_FILES)
	gcc $^ -o $@

%.o: %.c
	gcc $(INCLUDE) -c $^ -o $@

clean:
	rm -f main $(OBJ_FILES)
```

`all: main` has **no recipe lines underneath it** — just a dependency. That's valid: a target isn't required to have a recipe at all. When make processes `all`, it ensures `main` is up to date (rebuilding it if needed) and then simply has nothing left to do for `all` itself — a target can exist purely to group other targets/files together, with the real work living entirely in its dependencies. `run` is the one that actually executes the program, by depending on `all` (so a build happens first) and then running `./main`.

A related idiom, not used here but common in real Makefiles: some people prefer to make an empty recipe *explicit* rather than just omitting it, writing a no-op line like:

```makefile
all: main
	@:
```

`@` suppresses echoing the command (as introduced earlier), and `:` is the shell's built-in no-op ("do nothing, succeed"). `@:` as a recipe signals "this target intentionally has no work of its own" more clearly than a blank line does — useful mainly as documentation for the next reader, since behaviorally it's the same as no recipe at all.

The same `@` applies to any recipe line, not just placeholder ones — `run` and `clean` are good candidates in this project:

```makefile
run: all
	@./main

clean:
	@rm -f main $(OBJ_FILES)
```

Without `@`, `make clean` prints the `rm -f ...` line itself before running it — noise for a command whose whole point is "quietly delete some files." With `@rm -f ...`, only the command's own output shows (normally nothing, since `-f` suppresses `rm`'s complaints too) — same idea applied to `./main`: `@./main` shows the program's actual output without first echoing `./main` as a line of its own.

## Chapter 4 — Modularizing the Makefile

Every chapter so far has lived in a single `Makefile` — fine for a small project, but as a build grows (more variables, more rules, settings that differ per environment) a single flat file gets harder to navigate and harder to reuse across projects. This chapter looks at splitting a Makefile into multiple files and pulling them back together with `include` (introduced briefly back in Chapter 2's closing grab-bag), so related pieces — variables, rules, tool-specific settings — can live in their own files instead of one growing block.

### A makefile doesn't have to be named `Makefile`

Chapter 1 established that `make` looks for a file literally named `Makefile` by default. But the file can be named anything — you just have to tell `make` which file to use, with `-f`:

```
$ make -f prithvi.txt
```

This works with any filename, including one with no special meaning to `make` at all (`prithvi.txt` here). In practice, though, people conventionally give a non-default makefile the extension `.mk` (e.g. `prithvi.mk`) — a signal to anyone reading the file tree that "this is a makefile," the same way `.py` or `.sh` signals a file's purpose, even though `make` itself doesn't care what the extension is.

### Including a file from a subdirectory

`include` (from Chapter 2) isn't limited to files sitting next to the main Makefile — it can pull in a `.mk` file from a subdirectory too, by giving its relative path:

```makefile
include somedir/includeme.mk
```

Everything in `includeme.mk` — variables, rules, anything else a Makefile can contain — is pulled in as if it had been written inline at that point in the main Makefile. This is the mechanism this chapter builds on: pieces of the build (variables, rules, per-tool settings) can each live in their own `.mk` file, organized into subdirectories, and get stitched together with a handful of `include` lines in the main Makefile.

### Variables inside an included file behave exactly as if written inline

Since `include` is just textual inclusion, a variable defined inside an included `.mk` file is subject to the same rules as any other variable — Chapter 2's `=`/`?=`/command-line-override behavior all still apply, exactly as if that line had been written directly in the main Makefile. `includeme.mk`:

```makefile
PIYUSH =

$(info value of PIYUSH = $(PIYUSH))
```

```
$ make PIYUSH=1
value of PIYUSH = 1
make: 'all' is up to date.
```

Even though `PIYUSH` is assigned (empty, via plain `=`) inside the included file rather than the main Makefile, the command-line override `make PIYUSH=1` still wins — command-line assignments take priority over a plain `=` wherever that `=` happens to live.

Switching the included file to use `?=` instead confirms the other half of that behavior — conditional assignment, applying only when the variable isn't already set from the command line:

```makefile
PIYUSH ?= 1

$(info value of PIYUSH = $(PIYUSH))
```

```
$ make PIYUSH=2
value of PIYUSH = 2
make: 'all' is up to date.
$ make
value of PIYUSH = 1
make: 'all' is up to date.
```

With `PIYUSH=2` passed on the command line, that value wins and `?= 1` never takes effect. Run plain `make` with nothing passed in, and `?= 1` supplies the default. Same `?=` semantics from Chapter 2, unaffected by the variable having moved into a separate included file.

### A real-world use for `=` vs `?=`: naming the compiler

`gcc` has been hardcoded directly into every recipe so far. A more realistic Makefile pulls it out into a variable instead:

```makefile
CC ?= gcc
CFLAGS ?= -Wall

main: $(OBJ_FILES)
	$(CC) $^ -o $@

%.o: %.c
	$(CC) $(INCLUDE) $(CFLAGS) -c $^ -o $@
```

Both forms get overridden the same way from the command line (`make CC=clang`, `make CFLAGS="-O2 -g"` wins regardless of `=` or `?=` in the file) — that part of command-line precedence doesn't depend on which operator was used. The real reason to reach for `?=` here specifically is the **environment**: `CC` is a conventional variable name that's commonly already set as an environment variable (recall from Chapter 2 that make auto-imports the shell environment as make variables) — maybe the user's shell, CI config, or a cross-compilation setup already exports `CC=aarch64-linux-gnu-gcc`. `CC ?= gcc` respects whatever's already there and only falls back to `gcc` if nothing set it; `CC = gcc` would silently clobber that existing value with `gcc` every time, which is rarely what you want for a variable like `CC` or `CFLAGS` that's meant to be configurable from outside the Makefile.

### Multi-line variables (macros) with `define` ... `endef`

A plain variable (`VAR = value`) holds a single line of text. `define ... endef` defines a variable whose value spans **multiple lines** — effectively a reusable chunk of recipe, given a name:

```makefile
define some_macro
	echo "Hello World"
	echo "Hello World! Again!" $@
endef
```

Referenced the same way as any other variable, `$(some_macro)`, but used inside a recipe:

```makefile
main: $(OBJ_FILES)
	$(GCC) $^ -o $@
	$(some_macro)

%.o: %.c
	$(GCC) $(INCLUDE) -c $^ -o $@
	$(some_macro)
```

```
$ make -n
gcc -I./include/magic -I./include/magic2 -c src/msg/msg.c -o src/msg/msg.o
echo "Hello World"
echo "Hello World! Again!" src/msg/msg.o
gcc -I./include/magic -I./include/magic2 -c src/main.c -o src/main.o
echo "Hello World"
echo "Hello World! Again!" src/main.o
gcc src/msg/msg.o src/main.o -o main
echo "Hello World"
echo "Hello World! Again!" main
```

Each line inside `some_macro` becomes its own recipe line wherever `$(some_macro)` is used — the two `echo`s get spliced in after every rule that references it. Notice `$@` inside the macro body still resolves correctly each time: `src/msg/msg.o` and `src/main.o` in the pattern rule's two invocations, then `main` in the `main` rule — `$@` isn't fixed when the macro is defined, it's resolved fresh against whichever rule's recipe is actually running `$(some_macro)` at the time. That's what makes a `define` block genuinely reusable across multiple rules, rather than a fixed, one-off string: the same macro, dropped into different recipes, automatically picks up each recipe's own target, dependencies, etc. through the usual automatic variables.