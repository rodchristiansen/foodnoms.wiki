# What Runs Unattended

The single most important thing to know about this tool: **reads and writes have completely
different requirements.** Reads need nothing but the file. Writes need an unlocked Mac with a
logged-in GUI session.

Everything below was measured against a live 16,495-entry library, not inferred from Apple's
metadata.

## Reads: no GUI, no app, no unlock

These open a snapshot of the database and touch no other process. They work over SSH, with
Foodnoms closed, and while the Mac's screen is locked.

| Command | Typical |
|---|---|
| `doctor` | 0.4s |
| `catalog` | 0.3s |
| `search` · `resolve` | 0.4s |
| `day` · `meals` · `resolve-meal` · `barcodes` | 0.1s |

All take `--json`. This is the surface you can drive from a phone with no caveats at all.

## Writes: run while locked; imports need the screen

Writes dispatch App Intents through a Shortcut, and `shortcuts run` executes while the Mac
is locked — verified with the lock state read before, between and after a silent control, a
direct Foodnoms intent, and the real bridge dispatch. `log` completes in about a second,
locked or not, and `goal` in a few. Every write is still queued to a file first, so one that
does not land stays pending for `flush` or the drain agent.

What needs the screen is **importing** a Shortcut: each signed file opens an "Add Shortcut"
preview that must be confirmed, so `--publish` is an unlocked-Mac operation. The generator
confirms the preview itself through Accessibility.

Two things look exactly like "locked blocks runs" and are not. `shortcuts run` with no `-i`
reads stdin to EOF before it starts, so under an agent harness whose stdin never closes the
run never begins — `sample` shows the CLI in `NSFileHandle.readToEnd()`. And a shortcut that
shows its result (Show Result, Choose from List) blocks until someone clicks, so a runtime
control must be a silent one.

## The macro rule

`log` **requires calories, protein, carbs and fat.** Foodnoms is configured with
`requireMacros`, and when one is missing it does not fail — it puts up its own dialog ("How much
total fat?") and waits. On a headless run nobody can answer that, so the Shortcut never returns.

`foodnomsctl` refuses up front rather than letting you hang:

```
$ foodnomsctl log "Cold brew" --calories 15 --protein 1
log needs --carbs, --fat: Foodnoms is configured to require calories, protein,
carbs and fat, and it asks for a missing one in a dialog rather than failing —
which never returns on a headless run. Pass 0 if a macro really is zero.
```

Fiber, sugars and sodium are genuinely optional. Pass `0` where a macro really is zero.

## What is deliberately not available

Three Foodnoms intents would be useful and are not wrapped, because none of them can run without
a human:

- **`SearchFoodnomsDatabaseIntent`** and **`SearchFoodLibraryIntent`** present the food picker
  and block until someone chooses, despite declaring `openAppWhenRun: false`. Settled: they
  cannot be wrapped.
- **`AskFoodnomsAIIntent`** declares a required, entity-typed `mealType`, and Shortcuts resolves
  entities through picker UI — there is no value a generated action can put there.
- **`LogWeightIntent`** takes a measurement rather than a number, needing a payload this
  generator does not model.

These are collected as asks in [docs/feature-requests.md](https://github.com/rodchristiansen/foodnomsctl/blob/main/docs/feature-requests.md).

## Running from a phone

The practical shape: read anything, any time. Write whenever, and let the queue and the drain
agent deal with when the Mac is actually able to. Nothing is lost while the Mac is locked, and
nothing needs re-entering afterwards.
