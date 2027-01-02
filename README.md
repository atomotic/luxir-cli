# luxir-cli

A command line client for the [Luxir](https://luxir.org) search server, written as a single Nushell script. It follows the [HTTP API of the development docs](https://luxir.org/docs/latest/guide/http-api/) (nightly), so some commands may not work on older releases.

## Install

You need [Nushell](https://www.nushell.sh) on your `PATH` (tested with 0.118) and a running Luxir server (tested with 0.2.0-dev).

```sh
chmod +x luxir-cli
ln -s "$PWD/luxir-cli" /usr/local/bin/luxir-cli   # or any directory on your PATH
luxir-cli info
```

<details>
<summary>Tab completion (zsh)</summary>

With [oh-my-zsh](https://ohmyz.sh), link `_luxir-cli` into its custom completions, then clear the completion cache and restart the shell:

```sh
mkdir -p ~/.oh-my-zsh/custom/completions
ln -s "$PWD/_luxir-cli" ~/.oh-my-zsh/custom/completions/_luxir-cli
rm -f ~/.zcompdump*
exec zsh
```

Without oh-my-zsh, add the repository to your `$fpath` in `~/.zshrc`, before any existing `compinit` line:

```sh
fpath=(/path/to/this/repository $fpath)
autoload -Uz compinit && compinit
```

It covers commands and options, and asks the running server for collection and tenant names. After `@`, JSON arguments complete file names.

</details>

## Quick start

```sh
luxir-cli collections create books
luxir-cli docs add books '[{"id":"b1","title_t":"Dune","year_i":1965},{"id":"b2","title_t":"Dune Messiah","year_i":1969}]' --commit
luxir-cli search books 'title_t:dune' --filter 'year_i:>=1966' --docs
luxir-cli collections delete books
```

Suffixes such as `_t` (text) and `_i` (integer) come from Luxir's built-in field templates. Define other fields with `schema set`.

Writes become searchable only after a commit. Pass `--commit`, or run `docs commit` once after several writes.

## Commands

Run any command with `--help` for all its flags.

| Command | Purpose |
|---|---|
| `info` | Server version, commit and CPU target |
| `health`, `ready` | Liveness and readiness |
| `stats` | Node statistics |
| `metrics` | Prometheus metrics |
| `tenants` | Tenants that own a collection |
| `replication` | Replication status |
| `collections list` | List collection names |
| `collections create NAME [--schema JSON]` | Create a collection |
| `collections delete NAME [--yes]` | Delete a collection and its data; there is no undo |
| `collections rename FROM TO` | Rename a collection |
| `collections swap A B` | Exchange two names |
| `collections split FROM --parts N` | Divide a collection into new ones |
| `collections stats NAME` | Statistics of one collection |
| `schema get COLLECTION [--resolved]` | Show the schema |
| `schema set COLLECTION JSON [--replace-all]` | Add definitions, or replace the schema |
| `docs add COLLECTION JSON` | Add or replace one document or an array |
| `docs import COLLECTION [FILE]` | Stream NDJSON from a file or stdin |
| `docs export COLLECTION [FILE]` | Write documents as NDJSON |
| `docs get COLLECTION ID...` | Fetch committed documents by ID |
| `docs delete COLLECTION ID...` | Delete documents by ID |
| `docs commit COLLECTION` | Commit pending changes |
| `search COLLECTION [QUERY]` | Search |
| `api METHOD PATH [JSON] [--admin]` | Send any other request |

`docs add`, `docs import` and `schema set` create the collection if it does not exist, so check the spelling of its name.

## Examples

```sh
# Sort by several clauses, count matches, choose fields
luxir-cli search books 'title_t:dune' --sort 'year_i desc; id asc' --count --fields id,title_t

# Send a full request body; other flags are applied on top
luxir-cli search books --body '{"query":"title_t:dune","limit":5}'

# Add a field
luxir-cli schema set books '{"fields":{"author":"string"}}'

# Copy a collection
luxir-cli docs export books | luxir-cli docs import books_copy --commit

# Rename keys while importing
echo '{"isbn":"b3","name":"Children of Dune"}' | luxir-cli docs import books --field-map isbn:id,name:title_t --commit
```

## JSON arguments

Arguments that take JSON accept inline text, `@file.json`, or `-` for stdin. `docs add` and `schema set` also read piped stdin when the argument is omitted.

## Output

Results are printed as indented JSON. The exceptions are `metrics` (Prometheus text) and `docs export` (NDJSON). `search --docs` prints only the documents, without the response envelope.

```sh
luxir-cli search books --docs | jq -c '.[]'
```

Errors go to stderr with exit code 1. That includes updates where only some documents failed, which Luxir reports with HTTP 200.

## Configuration

| Variable | Default | Meaning |
|---|---|---|
| `LUXIR_URL` | `http://127.0.0.1:9400` | Data listener |
| `LUXIR_ADMIN_URL` | `http://127.0.0.1:9402` | Admin listener: creating and changing collections, schema writes, stats |
| `LUXIR_FORMAT` | `json` | Set to `table` for Nushell tables |

`collections`, `schema` and `stats` commands accept `--tenant`. Search and document commands always use the default tenant.

## License

Public domain, under the [Unlicense](LICENSE).
