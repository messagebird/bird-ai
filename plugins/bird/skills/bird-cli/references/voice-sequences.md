# Voice sequences

A **sequence** (`vsq_…`) is a call flow: a graph of nodes that answers, plays prompts, gathers keypad input, dials, calls webhooks and exits. It keeps one editable **draft** and immutable **published versions**. A number routed to the sequence, or a call placed with `bird voice calls create`, runs its active version.

Voice sequences are in preview: steps, entry data and the definition format can change in ways that break existing sequences and requests. Read node contracts from the catalogue each time rather than reusing a remembered shape.

- `bird voice sequences` covers the sequence: `list`, `get`, `create`, `update`, `duplicate`, `validate`, `publish`, `pause`, `resume`, `archive`, `unarchive`, `delete`.
- `bird voice sequences draft`: `get`, `update`, `validate`, `preview`.
- `bird voice sequences versions`: `list`, `get`, `rollback`, `restore-draft`.
- `bird voice sequences node-types` and `templates`: the catalogue to author from.
- `bird voice sequences runs`: `list <vsq_…>`, `get <run-id>`, `steps list <run-id>`, `cancel <run-id>`.

Statistics, real-call draft tests and node-version upgrades are in the dashboard only, under https://bird.com/dashboard/w/voice/sequences.

## Permissions

Reads need `voice_management:read`. Every write needs `voice_management:write`, and so do `validate` and `draft preview`, though they save nothing. The read-only baseline of a plain `bird auth login` has no Voice management scope, so even `node-types list` returns `403`. Step up before the first command, as [authentication](authenticate.md) describes.

## Author, check, publish

```
bird voice sequences node-types list                          # node contracts, exact versions, examples
bird voice sequences validate --body-file check.json          # {"definition": {...}}; saves nothing
bird voice sequences create "Support line" --body-file new.json   # {"definition": {...}}; draft revision 1
bird voice sequences draft preview <vsq_…> --entry-node-id start --trigger-data '{}'
bird voice sequences publish <vsq_…> --expected-revision 1
```

- A definition is `{"schema_version": 1, "expression_environment": "bird.cel.v1", "nodes": [...]}`, and it travels only in `--body-file`. Every node names an exact `type_version` from `node-types`. `--example` on `validate`, `create` and `draft update` prints a runnable three-node definition: start, a `voice.say` greeting and an exit.
- `validate` returns node and field problems for an unsaved definition. `create` and `draft update` save incomplete definitions; only `publish` requires a valid one.
- `draft update <vsq_…> --expected-revision <n> --body-file draft.json` replaces the whole definition. Read the revision with `draft get`; a stale one is a `409` and changes nothing.
- `draft preview` follows one path from an entry node with hypothetical outcomes from `node_samples` in `--body-file`. It places no call and produces no audio. A media node with no sample stops the path with `outcome: incomplete`, so to reach the example's exit, send `{"node_samples": [{"node_id": "greet", "port": "next", "output": {}}]}`. Add `definition` to the body to preview an unsaved one.
- `publish` blocks on problems with `200` and `version: null`, and changes nothing. Check that `version` is set before reporting success or routing a number. A new sequence starts enabled, so its first published version serves new calls at once. `pause` stops new calls from starting it; `resume` restarts them.
- `versions rollback <vsq_…> <version-id> --expected-revision <n> --yes` makes a retained version active and replaces the draft with it. Like `publish`, it returns `version: null` with the blocking problems when it activates nothing. `versions restore-draft` only copies a version into the draft.
- `delete` permanently hides the sequence and its run history and cancels its active calls; remove its number routes first. `archive` keeps both readable, and `unarchive` returns the sequence paused.

## Route a number

Routing a number replaces whatever answers it today, so read the number first and confirm with the user before switching a number that already routes to a ring group, trunk or another sequence.

```
bird voice numbers get <vnu_…>                                 # current inbound_configuration
bird voice numbers update <vnu_…> --route sequence --sequence-id <vsq_…> --entry-node-id start
```

The sequence needs an active version (`active_version_id` on `get`), and the entry node must exist in that version.

## Runs

`runs list <vsq_…>` returns run summaries, newest first. `runs get <run-id>` and `runs steps list <run-id>` also read an inline call's run, which belongs to no sequence: take the run ID from `bird voice calls create`'s `sequence.run_id`. Details expire 30 days after a run ends; the summary remains. `runs cancel <run-id>` asks a live run to stop.
