# ONS Energy Lakehouse

Portfolio project, built solo. Ingests Brazilian power-sector open data from ONS
(Operador Nacional do Sistema Elétrico) — hourly load and generation by source —
into a Databricks lakehouse with Delta tables, orchestrated by Airflow, deployed
with CI/CD and IaC. Goal: practice Docker, Airflow, Lakeflow pipelines, Delta,
Terraform and GitHub Actions on real data, at zero or near-zero cost.

## Scope
- **Analytical goal:** generation mix vs load per subsystem, hourly and daily.
- **Data:** ONS balance and per-plant datasets from 2021 (`docs/adr/0001`).
  Domain terms are defined in `GLOSSARY.md`.
- **Later extension:** curtailment. Keep subsystem and timestamp keys joinable.

## Architecture (target)
- **Ingestion:** Python script in a Docker container. Downloads ONS files and
  uploads them to a Unity Catalog Volume via the Databricks API/CLI.
- **Orchestration:** Airflow, run locally with Docker Compose. Triggers ingestion
  and the Databricks job. Airflow is the only orchestrator (no Azure Data Factory).
  The DAG runs daily, catches up missed days and reloads files whose modification
  date changed. Loads must be idempotent.
- **Transformation:** one Lakeflow Spark Declarative Pipeline, bronze → silver → gold
  Delta tables, with expectations for data quality. Python and SQL only.
- **CI/CD:** GitHub Actions — lint, tests, deploy with Databricks Asset Bundles.
- **IaC:** Terraform. Workspace-level Databricks resources on Free Edition;
  on Azure also resource group, ADLS Gen2, access connector and workspace.

## Phases
1. **Build everything on Databricks Free Edition** ($0). This is where most work happens.
   About 6 weeks at 8 h/week, no hard deadline. Done when:
   - an Airflow run produces gold tables with expectations
   - tests pass and GitHub Actions deploys the bundle
   - Terraform manages some workspace resources
   - the README has an architecture diagram and one simple dashboard exists
2. **Azure sprint** (at most 2 days of provisioned resources, US$20 spending target,
   not enforced by Azure): provision with `terraform apply`, land raw data in ADLS,
   connect via Unity Catalog external location, prove it works, capture evidence,
   then `terraform destroy`.

## Known constraints — design around these
- Free Edition is serverless only; no custom clusters. No R or Scala.
- Free Edition restricts outbound internet to trusted domains. Do NOT fetch ONS
  data from inside Databricks; ingestion runs outside (Docker) and uploads files.
- Free Edition has no custom storage / external locations. ADLS exists only in phase 2.
  Keep storage paths configurable (Volume path vs `abfss://`).
- Free Edition: one active Lakeflow pipeline per pipeline type; max 5 concurrent
  job tasks. Design one pipeline, not many.
- Azure Databricks trial requires a pay-as-you-go subscription with no spending
  limit. Every Azure action can cost money.
- Unverified: whether the Databricks Terraform provider works with a personal
  token on Free Edition. Test before relying on it.

## Commands
<!-- Fill in as they exist. Keep this to the exact commands. -->
- Lint: TBD
- Tests: TBD
- Local Airflow: TBD
- Deploy bundle: TBD

## How to work with me
- Be direct. Do the task, then a short summary of what changed. No unrequested
  explanations, tutorials, background or alternatives. I'll ask when I want more.
- Edit one file at a time. Before touching another file, stop and ask.
- For a new step that spans several files, list the plan in up to 5 bullets and
  wait for my OK before editing.
- Don't add libraries, services or tools I haven't approved.
- If something fails, show the error and your hypothesis before changing code.
- When you state a version, limit or API behavior I didn't ask about and it matters
  for the decision, link the official docs. If unsure, say so.
- Never run `terraform apply`/`destroy`, deploy to Azure, or `git push` without my
  explicit OK in the conversation. Point out any action that may cost money.
- Suggest commit messages (Conventional Commits); I make the commits.
- Talk to me in English. Code, comments, commits and docs in English.

## Branches
- Never edit files on `main`. Exception: `PROGRESS.md` and ADR/GLOSSARY updates
  at session close.
- Before the first edit of every task, run `git branch --show-current` and
  `git status --short`.
- Name: `<type>/<kebab-case-slug>`, type from Conventional Commits
  (`feat`, `fix`, `docs`, `chore`, `ci`, `infra`, `test`, `refactor`).
  One branch per approved plan step.
- Propose a new branch when: a plan was just approved; the change is unrelated
  to the current branch's scope; or the current branch already merged or no
  longer matches its purpose.
- Wrong-branch warning, before editing, in this format:
  > **Branch check:** on `X`, but this task belongs on `Y`, because [reason].
  > Suggested: `git switch -c Y`

  Then wait for my OK. Don't switch, create, merge, delete or push branches
  on my behalf.
- If uncommitted changes exist when proposing a switch, list them and say
  they will carry over.
- When a branch's work is done, say so and suggest the merge/PR; I do it.

## What to do after every plan session
- After I approve a plan and before we execute it, create a new entry in `docs/adr/`
  with the decisions that were made and the plan. Follow the format of the existing ADRs:
  - **File:** `docs/adr/NNNN-kebab-case-slug.md`, NNNN = next 4-digit number. Read the
    directory first. No frontmatter, no status, no date.
  - **Title:** `# ` plus a short phrase naming the decision (e.g. "Keep every raw file
    revision"). No "ADR N:" prefix.
  - **Opening paragraph (no heading):** 2-3 sentences with the context, the decision
    and the reason. Say "we".
  - **`## Considered Options`:** bullets as `**Option**: why rejected`. Only options
    that were really weighed.
  - **`## Consequences`:** one short paragraph with the costs, the trade-offs and
    anything still open or untested.
  - Use terms from `GLOSSARY.md`, bolded (e.g. **Revision**). Code identifiers in
    backticks. English. Keep it to about 15 lines; link other ADRs by number instead
    of repeating them.
  - If the plan has several independent decisions, write one ADR per decision. Put
    the plan (up to 5 bullets) in a `## Plan` section after `## Consequences`.

## Session log
When I ask to close the session, update `PROGRESS.md` (what was done, open
issues, next step; max 5 lines) and propose ADRs for `docs/adr/` and terms for
`GLOSSARY.md` for my approval. Don't update `PROGRESS.md` otherwise.
