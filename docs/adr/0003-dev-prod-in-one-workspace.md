# Dev and prod in one workspace

Free Edition allows only one workspace, so dev and prod are two Databricks Asset Bundle targets in it, writing to separate catalogs or schemas. Dev is deployed from the local machine and prod from GitHub Actions on `main`.

## Considered Options

- **Single environment**: less setup, but CI/CD would have no promotion step to practice.

## Consequences

The separation is by naming only: both environments share the workspace and its quotas. Whether to separate by catalog or by schema is still open until tested on Free Edition.
