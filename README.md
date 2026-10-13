# gofigure

gofigure is a code collection containing Go. Source modules cover `list`, `list_test`, `set`, `set_test`.

## Repository layout

- `collections/` — 4 tracked file(s); source examples: `collections/list/list.go`, `collections/list/list_test.go`.
- `common/` — 2 tracked file(s); source examples: `common/common.go`, `common/common_test.go`.

## Local setup

Run each package setup block from the repository root. For workspace repositories, install dependencies at the root before running application-specific scripts.

Clone this repository and enter its directory:

```sh
git clone https://github.com/stanleyHayes/gofigure.git
cd gofigure
```

### Go module: `go.mod`

Use Go 1.20 or a compatible toolchain.

```sh
go mod download
go build ./...
go test ./...
```

## Source entry points

- [collections/list/list.go](collections/list/list.go)
- [collections/list/list_test.go](collections/list/list_test.go)
- [collections/set/set.go](collections/set/set.go)
- [collections/set/set_test.go](collections/set/set_test.go)
- [common/common.go](common/common.go)
- [common/common_test.go](common/common_test.go)
- [main.go](main.go)

## Development notes

Commands above come from the tracked manifests and source layout. External services and runtime configuration may be required. Documentation updates do not establish that the application is deployed or that its tests pass.

## Previous project notes

# gofigure
