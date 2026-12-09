# Ingest incrementally by source file metadata

We send a HEAD request for each expected ONS file and download only those whose `Last-Modified` or `ETag` differs from the last stored values, uploading each changed file as a new **Revision** (see 0002). ONS rewrites only the current-year balance file and the current-month per-plant file, so a daily run touches about two files, is idempotent, and catches up missed days because it compares against stored state, not the calendar.

## Considered Options

- **Full snapshot reload**: re-transfers unchanged data daily (the 2021 per-plant file alone is 47 MB) and makes identical copies indistinguishable from true **Revisions**.
- **Ledger with SHA-256 content hash from the start**: exact deduplication, but more code and state before the simple version is proven. It is added later on top of this method.

## Consequences

A header change without a content change stores a duplicate **Revision**, which the later hash ledger will remove. `ETag` is not a content hash (multipart uploads carry a `-N` suffix, e.g. per-plant 2021), so `Last-Modified` is the primary signal. Last-seen values are kept in one JSON state file per dataset in the Volume. Whether the Free Edition Files API accepts the 47 MB file is untested.

## Plan

- Config and pure logic with tests: S3 folders, file-name patterns (balance yearly; per-plant yearly for 2021, monthly from 2022-01), expected file list, change detection, behind uploader and state-store interfaces.
- Volume upload spike: upload and read back one file and the 47 MB 2021 per-plant file; check filenames and permissions.
- Real uploader and state store, then the Dockerfile.
- Add the SHA-256 ledger afterwards.
