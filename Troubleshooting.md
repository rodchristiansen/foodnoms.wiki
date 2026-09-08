# Troubleshooting

Run `foodnomsctl doctor` first. It is the answer to most of what follows.

## Reads return nothing, or data that stops years ago

FoodNoms has moved its database twice, and both earlier stores are still on disk and still
populated — one stops in 2022, the other in 2025. Point at either and every command answers
confidently with stale data.

`doctor` names the live store and lists the ones it skipped. If it reports a store you did not
expect, that is the finding.

## `doctor` cannot open the store

The container is TCC-protected. The process running `foodnomsctl` needs **Full Disk Access** —
that is your terminal or your agent host, not the CLI, because macOS attributes access to the
responsible process.

A launchd agent does not inherit it, which is why the write queue lives under `~/.local/state`
rather than in iCloud.

## `log` says it needs macros

```
log needs --carbs, --fat: FoodNoms is configured to require calories, protein,
carbs and fat...
```

Working as intended. FoodNoms would otherwise put up a dialog and wait forever. Pass `0` if the
macro really is zero. Fiber, sugars and sodium are optional.

## A write says "queued" and nothing happens

Check the screen is unlocked, then:

```bash
foodnomsctl flush
tail ~/Library/Logs/foodnomsctl-flush.log
ls ~/.local/state/foodnomsctl/queue/pending/
```

A file ending `.claimed` means a drain took it and did not finish — it will not be retried
automatically, which is deliberate: an unfinished write is safer left alone than repeated. Move
it back to a plain `.json` name to retry it, once you are satisfied it did not land.

## `shortcuts run` hangs

Not the screen lock — runs execute while locked. Three real causes, in order of likelihood:

- **No `-i`.** `shortcuts run` with no input file reads stdin to EOF before it starts; under an
  agent harness stdin is a pipe that never closes. `sample <pid>` shows
  `NSFileHandle.readToEnd()`. Pass `-i <file>` or `< /dev/null`.
- **A dialog is waiting.** A FoodNoms prompt for a missing macro, a picker from an entity that
  did not bind, or a shortcut that shows its own result. Cancel it and the run ends.
- **A pending run is holding the queue** for one of the reasons above; runs behind it wait.

Importing, unlike running, does need the screen: each signed file opens a preview that must
be confirmed.

## "Couldn't find shortcut"

The bridge is not installed under the name the CLI dispatches to. `doctor` names any near-miss.
Either rebuild it or point at what is there:

```bash
export FOODNOMSCTL_BRIDGE="FoodNomsCTL Bridge 3"
```

Remember that importing never replaces, so a rebuild may have landed beside the old copy under a
numbered name.

## An import did nothing

Most likely it did something: it opened an "Add Shortcut" preview that nobody confirmed, and
every import after it is queued behind it. `--publish` confirms its own preview; for anything
else, `activate` Shortcuts and press Return once per pending preview, or close them via their
close buttons. Then the causes below.

## An import did nothing (other causes)

Three silent causes: a locked screen, an open Shortcuts editor window, or a bare `open` instead
of `open -a Shortcuts`. Close the editor, unlock, and verify by reading the library back rather
than assuming — and copy the `-wal` when you read it, or you may be looking at a stale snapshot.

## Duplicate entries

Two known causes, both fixed, both worth recognising if you see them again: two drainers running
at once, and write verification giving up before FoodNoms had committed. See
[The Write Queue](The-Write-Queue) for what stops them and
[Correcting the Log](Correcting-The-Log) for cleaning up.

## An entry landed on the wrong day

Dates are stored in UTC; the app buckets by local day. A bare `YYYY-MM-DD` passed to `--date`
logs at noon deliberately, because midnight is the boundary a timezone offset pushes across.
`edit --to` converts before writing back for the same reason.

## The bridge is not in its folder

`foodnomsctl-bridge --file "<bridge name>"` files an installed bridge. If it reports a picker,
the folder literal did not bind — check that the folder still exists under that name with
`--folders`; the identifier is read fresh from the Library record each time, so a renamed folder
just needs `folder:` in `intents.yaml` updated.

## Everything worked yesterday and now nothing does

The schema is FoodNoms' internal shape, not a published API, and it has already migrated once
from Core Data. `doctor` fails loudly on schema drift rather than returning quietly wrong
answers — that is what it is for.
