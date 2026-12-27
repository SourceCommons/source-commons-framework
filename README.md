# Source Commons Framework

Source Commons Framework is an open, versioned framework for documenting data sources, data tools, source evaluations, reusable skills, and practical reuse cases.

This repository is the home of the framework itself. It stores the canonical CSV schemas, existing CSV records, and the written rules that explain how the standard is governed and maintained. The public website also stores live catalogue contributions.

## Purpose

The framework helps teams describe sources in a way that is simple enough for CSV workflows and structured enough to connect with established metadata, knowledge graph, and code provenance ecosystems.

It is designed for:

- Open data portals and public catalogues.
- Structured datasets with stable access paths.
- Fragmented sources such as reports, PDFs, web pages, filings, decisions, and archives.
- Tools used to discover, clean, extract, validate, publish, or evaluate data.
- Dated evaluations that separate evidence from opinion.
- Skills that package reusable methods, prompts, workflows, context files, and tool combinations.
- Use cases that explain how sources can be reused responsibly.
- Wikidata identities and relationships that make sources easier to reconcile.
- GitHub repositories, users, and organizations that support tool provenance and reproducible use cases.

## Repository Contents

- `data/sources.csv`: source records.
- `data/tools.csv`: tool records.
- `data/evaluations.csv`: evaluation records.
- `data/use-cases.csv`: reuse case records.
- `data/skills.csv`: skill records.
- `skills/`: Markdown skill files with generated YAML frontmatter.
- `documentation.md`: field-level documentation for each CSV.
- `governance.md`: governance principles and review rules.

The public website also publishes a normalized Parquet snapshot of the public
framework graph. The operational export, schema, privacy boundary, and local
verification command are documented in the **Public Graph Export (Parquet)**
section of `documentation.md`.

The CSV files contain the framework structure and records already maintained in GitHub. They are not an exhaustive copy of the live catalogue. The public use cases directory combines existing CSV records with records stored by the website, using the live record when both have the same identifier.

## Standards Alignment

Source Commons Framework uses existing standards where they fit:

- DCAT for dataset and catalogue metadata.
- DQV for data quality dimensions, metrics, and annotations.
- Dublin Core Terms for titles, descriptions, publishers, identifiers, licences, spatial coverage, and temporal coverage.
- Wikidata for shared entity identifiers, topics, and curated relationships.
- GitHub REST API metadata for repositories, users, organizations, code provenance, and reproducibility links.
- Hugging Face Hub metadata for AI models, datasets, Spaces, discussions, and repository provenance.

Framework-specific fields extend these standards when practical reuse requires more detail, such as access cost, scraping position, join keys, legal risk, and workflow evidence.

## Contribution Model

Use public issues and pull requests to propose changes to the standard, including its schemas, documentation and governance. For a new public use case, use the website rather than preparing a CSV pull request:

1. Open the [Use cases directory](https://scframework.org/use-cases) and select **Add a use case** ([contribution form](https://scframework.org/contribute?recordType=use_case)).
2. Sign in or create an account. If sign-in takes you to Spaces, return to the use cases directory and select **Add a use case** again.
3. Complete the form and select **Publish**. Provide a title, sector and workflow summary, and document the relevant source identifiers, tools, join keys and strategy, results, licence constraints and limitations as applicable. Link reproducible evidence and disclose conflicts of interest according to the [review rules](governance.md).

The current form saves the record in the website's live catalogue; it does not create a GitHub pull request for that record. Publication does not imply independent review or endorsement. Existing CSV records remain part of the catalogue. For a proposed correction to a repository-maintained CSV record, discuss the change with the maintainers through an issue before opening a record pull request.

The website's [public graph export](https://scframework.org/open-data) is the route for downloading the normalized public catalogue graph.
