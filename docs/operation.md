# Operation and recovery

## Folders

All folders are in `BySoft Cam` below `RootDirectory`.

| Folder | Contents |
|---|---|
| `Output` | Requests of the agent |
| `Output\Step` | Downloaded drawings |
| `Output\Processed` | Requests that got a verdict |
| `Output\Error` | Requests without a verdict, or that could not be read |
| `Input` | Replies for the agent |
| `.staging` | Replies and archive steps that still wait. The service empties it by itself |

A reply never replaces one that the agent has not read yet. It waits in `.staging`, also when the service restarts.

The log is in `logs` beside the program, with one line per BySoft call and one line per checked part. The signed address of a drawing is not logged.

## Which part in BySoft is changed

Each request imports into its own folder in BySoft, below the folder from the settings. The service then uses only the exact address of that part.

- A part with the key of the same project and part type is used again.
- Any other part with the same name is refused. It is not changed and not deleted.
- `SavePartInBySoft` and `AlwaysImportGeometry` delete only parts with the key of the request.
- A part of this check that an operator changed still has the key. It is updated, replaced or deleted according to the settings.
- A new part that BySoft refuses to update, for example because of an unknown material name, is removed again, whatever the settings.

## Recover

| Message or situation | What to do |
|---|---|
| BySoft cannot be reached | Start the BySoft CAM API, then start the check again in QuotationFactory |
| BySoft gave no answer in time | Look whether BySoft is busy. For large parts, raise `BySoftApiTimeoutSeconds` |
| Part already exists and has no key of this check | Rename or remove that part in BySoft. This also happens when a check stopped just after the import and a new request follows |
| BySoft has more parts with the same name | Keep one of them |
| Service stopped during a check | Start it. A request without a reply is still in `Output` and is checked again |
| Two or more services use one agent folder | Stop all but one. Checks are kept apart inside one service only |
