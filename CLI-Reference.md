# Command-line interface

The entry point is `python -m skope` or the installed `skope` console script. Run commands from the repository root to use relative fixture/profile paths correctly.

## Syntax

```text
python -m skope serve   [--db FILE] [--host HOST] [--port PORT]
                         [--kristal DIR] [--recipe FILE] [--guidance FILE]
python -m skope meta    [--db FILE]
python -m skope preview [--db FILE] --recipe FILE
python -m skope export  [--db FILE] --recipe FILE --out ZIP
                         [--scope-key KEY] [--guidance FILE]
```

- `--db` defaults to `SKOPE_DB`, if set, otherwise the built-in Windows `D:` index path.
- `serve` defaults to loopback host `127.0.0.1` and port `8767`.
- `--kristal` is optional initial context; the UI can activate a workspace later.
- `--guidance` loads an optional Arketype guidance document for proposal export/startup.
- `preview` prints JSON; it requires the configured root to exist in the connected index.
- `export` writes a ZIP **working proposal** or **large-scope plan**, not an automatically approved canonical import.

## Examples

```powershell
python -m skope meta --db 'D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite'

python -m skope serve --db 'D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite' --port 8767

python -m skope preview --db 'D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite' --recipe 'fixtures/demo.recipe.json'

python -m skope export --db 'D:\EncyKlopedia\30_working\wikidata\wikidata.compact.sqlite' --recipe 'fixtures/demo.recipe.json' --out 'working-proposal.zip'
```

## Launcher differences

The included `Start_Skope.cmd` chooses `%LOCALAPPDATA%\Programs\Python\Python312\python.exe`, passes a fixed `--db` (overriding `SKOPE_DB`) and prints the local UI URL. It checks whether `indexed_bzip2` imports; a failure warns the user that full-record extraction is blocked but does not necessarily prevent indexed exploration.

No standalone CLI command in this version builds the global SQLite index, creates dump-sidecar locators, confirms identities without review, or writes a Kristal canon.

See [Installation](Installation) and [API Reference](API-Reference).
