# Keep every raw file revision

ONS republishes files it has already published, so ingestion stores each **Revision** as a new raw file in the Volume instead of overwriting the previous one, and silver takes the latest value per key. This keeps an audit trail and lets us reprocess from raw.

## Considered Options

- **Overwrite the raw file**: simpler and uses less storage, but previously published values are lost and cannot be reprocessed.

## Consequences

Raw storage grows with each revision, and silver must be able to order revisions of the same key.
