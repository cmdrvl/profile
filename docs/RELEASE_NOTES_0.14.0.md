# profile 0.14.0 (draft)

These notes record only behavior exercised during release preparation. No tag,
release, or package-manager update was created.

## What changes for users

- The library now exposes filesystem-free byte-slice operations through
  `profile::api`: inspect, suggest-key, draft, slice, and evolve. Callers pass
  caller-owned byte slices and explicit options; these operations do not read files,
  environment variables, the clock, or the witness ledger.
- New public API types are `api::BytesOptions` and
  `api::SliceBytesOutput`. The API also provides option-aware forms for
  explicit format/name, delimiter, worksheet, redaction, and output choices.
- The default feature set includes the CLI and tabular readers. Consumers
  building with `--no-default-features` get the filesystem-free core; CLI
  modules require the `cli` feature, and JSONL/Parquet/XLSX byte parsing
  requires the `tabular` feature.
- Existing CLI commands, JSON and human output, redaction behavior, exit
  codes, and witness records were unchanged in the comparison below.

## Compatibility checks performed

- The released Intel macOS 0.13.0 archive passed its published `SHA256SUMS`
  check before comparison.
- The paired CLI matrix covered 149 cases: contract/discovery surfaces,
  profile lifecycle commands, refusal paths, and format-aware commands over
  real repository fixtures in CSV, TSV, JSONL, Parquet, and XLSX forms. Each
  applicable command was checked in human and JSON output, with redacted and
  explicit forms where supported. All 149 cases matched in stdout, stderr,
  exit code, and written artifacts after normalizing only execution-path
  prefixes and per-run witness IDs.
- A separate witness comparison covered 17 cases: stats, suggest-key, and
  lint for all five formats, plus validate and freeze. All 17 CLI results and
  all 17 semantic witness records matched. Input hashes, output hashes,
  parameters, outcomes, exit codes, and record counts matched; only witness
  identity, predecessor, timestamp, and build identity were excluded.
- The API source and tests show no CLI dispatch or witness-shell replacement;
  the new API is a separate library surface.
