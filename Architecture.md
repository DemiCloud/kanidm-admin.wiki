# Architecture

kanidm-admin is written in pure Go and built on the DemiGlass GUI toolkit.

| Path | Responsibility |
|---|---|
| `cmd/kanidm-admin` | Flags and wiring |
| `internal/app` | Views and state |
| `internal/kanidm` | Client for the Kanidm REST API (`/v1/...`), with no UI imports |

Two rules shape the design:

- The window and the terminal share one widget tree, so features are written once.
- Network requests never run on the UI thread; results are posted back to it.

## Testing

`make vet test` runs the checks and unit tests against fake servers. `make compat`
runs opt-in tests against throwaway Kanidm servers on the loopback interface; see
[Compatibility](Compatibility) for the releases tested.

Further notes are in
[`docs/dev`](https://github.com/DemiCloud/kanidm-admin/tree/main/docs/dev).
