# Extended Quiver Tools

## qvextractscore

`qvextractscore` extracts PDB files from a Quiver file by filtering entries with
`QV_SCORE` metadata.

Usage:

```bash
qvextractscore <quiver_file> --filter "ddg<-50" [--filter "charge>-10"] [--outdir outdir]
qvextractscore <quiver_file> --filter "scoreX>=25" --list-only
```

Filters use the form `key<value`, `key<=value`, `key>value`, `key>=value`,
`key==value`, or `key!=value`. Multiple `--filter` arguments are combined with
AND logic, so an entry must pass every filter to match.

Options:

- `--filter`: score filter to apply. This option is required and may be repeated.
- `--outdir`: directory for extracted PDB files. Defaults to the current directory.
- `--list-only`: print matching tags without extracting PDB files.
- `--tag-out`: write matching tags to a file, one tag per line.

Examples:

```bash
qvextractscore designs.qv --filter "ddg<-50" --outdir selected_pdbs
qvextractscore designs.qv --filter "ddg<-50" --filter "charge>-10" --tag-out selected.tags
qvextractscore designs.qv --filter "scoreX>=25" --list-only
```
