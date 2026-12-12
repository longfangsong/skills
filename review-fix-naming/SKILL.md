---
name: review-fix-naming
description: Review the changes since a fixed point (commit, branch, tag, or merge-base) for bad names — names that don't say what a thing is or does, use the wrong part of speech, or ignore the project's domain vocabulary in CONTEXT.md — and rename them. Use when the user wants a naming review/cleanup of a branch, PR, or work-in-progress changes.
---

# Review & Fix Naming

Review the diff between `HEAD` and a fixed point for one question only:

**Does every name introduced or changed by this diff say exactly what the thing is or does, in the project's own vocabulary?**

Then rename the ones that don't. This skill both reviews **and** edits code.

## Process

### 1. Pin the fixed point

Whatever the user (or the calling skill) supplied is the fixed point — a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.

If none was supplied, ask for it.

For steps 3 to 6, please use the code diff between current workspace and the fixed point. 

### 2. Load the domain vocabulary

Read `CONTEXT.md` in the repo.

Note each term and its **avoid** aliases — those are the words the code should and should not use. If no `CONTEXT.md` exists, skip rule C below.

### 3. List the names in scope

From the diff, list every name that is **added or renamed**:

- types: structs, classes, enums, enum variants, interfaces/traits, type aliases
- functions, methods, closures bound to a name
- fields, properties, constants
- variables and parameters
- modules/files, if the diff adds them

**Out of scope:** names that only appear on `+` lines because a surrounding line changed but the name itself already existed at the fixed point. Do not rename code the diff didn't introduce.

Write the list down before judging — one line per name: `path:line  kind  name`.

### 4. Judge each name

Check each name against these rules, in order. A name fails if it breaks any of them.

**A. It says what it is / what it does.**
- Read where it's defined and where it's used. Can a reader who has never seen the code guess its meaning from the name alone?
- Fails: `data`, `info`, `item`, `obj`, `tmp`, `result` (when the scope is longer than a few lines), `handle`, `process`, `doStuff`, `manager`, `helper`, `util`, single letters outside tiny loops/lambdas, unexplained abbreviations.
- Fails: a name that lies — `getUser` that also writes to the DB, `isValid` that throws, `count` that holds a list.
- Fails: a name that is too narrow or too broad for what the thing now holds after the diff.

**B. The part of speech fits the kind.**

| Kind | Form | Good | Bad |
|---|---|---|---|
| type, field, variable, constant | noun / noun phrase | `retryPolicy`, `OrderLine` | `retry`, `ProcessOrder` |
| collection | plural noun | `pendingOrders` | `pendingOrderList`, `order` |
| function/method that does something | verb / verb phrase | `sendInvoice`, `parse_header` | `invoice`, `headerParser()` |
| function/method returning a value, no side effects | noun, or `get`/`compute`/`to`/`find` + noun — follow the repo's existing habit | `total()`, `toJson()` | `doTotal()` |
| boolean variable/field/method | `is`/`has`/`can`/`should` + adjective/participle | `isExpired`, `hasChildren` | `expired`, `checkExpired`, `flag` |
| event / callback | `on` + event, or past-tense event | `onSaved`, `OrderShipped` | `saveCallback` |

**C. It uses the domain vocabulary.**
- If the thing corresponds to a term in `CONTEXT.md`, the name must use that term.
- If the name uses one of a term's **avoid** aliases, it fails — rename to the canonical term.
- Do not invent domain terms that aren't in `CONTEXT.md`. If a name needs a domain concept that isn't there, report it instead of renaming.

**D. It follows the language's and the repo's conventions.**
- Casing per language (`snake_case` in Rust/Python, `camelCase` in JS/TS/Java, etc.) and per the surrounding code.
- Consistent with sibling names: if neighbours use `fetchX`, don't add `loadY` for the same kind of operation.

### 5. Decide what to rename

Pick the new name by fixing every rule it failed at once. Prefer the shortest name that is still unambiguous in its scope.

### 6. Rename

For each rename:

1. Prefer the language server / IDE rename if available. Otherwise find **every** reference with a word-boundary search. Also check strings, docs, comments, tests, and other files the diff did not touch that reference the name.
2. Change the definition and all references. Keep comments and docstrings in step with the new name.
3. If a file or module is renamed, use `git mv` and update imports.
4. Don't change anything else — no reformatting, no logic changes, no "while I'm here" fixes.
