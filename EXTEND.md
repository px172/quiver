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

## qvseq

`qvseq` extracts protein sequences from each tag in a Quiver file for one or
more requested PDB chain IDs.

Usage:

```bash
qvseq <quiver_file> --chain A
qvseq <quiver_file> --chain A --chain B --format tsv
qvseq <quiver_file> --chains A,B
```

By default, output is FASTA with headers in the form `tag|chain:<chain_id>`.
Use `--format tsv` to write `tag`, `chain`, and `sequence` columns instead.
Unknown or non-standard residue names are written as `X`; selenomethionine
(`MSE`) is written as `M`.

Options:

- `--chain`: chain ID to extract. This option may be repeated.
- `--chains`: comma-separated chain IDs to extract.
- `--format`: output format, either `fasta` or `tsv`. Defaults to `fasta`.
- `--include-missing`: include requested chains with empty sequences when a tag
  does not contain that chain.

Examples:

```bash
qvseq designs.qv --chain H --chain L > antibody_chains.fasta
qvseq designs.qv --chains A,B --format tsv > chain_sequences.tsv
```
