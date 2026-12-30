# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Molecular Oncology Almanac (moalmanac) is a curated knowledge base linking molecular alterations in cancer to therapeutic response and prognosis. Most work here is curation: editing JSON records in `referenced/`.

## Environment

Run all Python, pytest, and ruff commands from the repository root in the `moalmanac-db` conda environment. If it is not active, prefix each command with `conda run -n moalmanac-db`, for example `conda run -n moalmanac-db pytest tests/`. If it does not exist, ask before creating it from `environment.yaml`. Do not create a venv.

## Where things live

- `referenced/`: source of truth for the relational schema, one JSON table per entity. Edit these.
- `dereferenced/`: generated from `referenced/`, one file per record. Never edit by hand.
- `schemas/`: JSON Schemas for both.
- `molecular-oncology-almanac.json`: legacy flat database, still used by the existing browser, API, and algorithm. Leave it alone unless the task names it.

## Changing content

1. Find the records to reuse (gene, disease, therapy, coding, biomarker, proposition) before adding new ones, and copy the shape of a neighboring record.
2. Edit the tables in `referenced/`.
3. Update `last_updated` in `referenced/about.json`, and in `referenced/agents.json` for the source organization.
4. Regenerate, then test. Tests read `dereferenced/` too, so the order matters:

   ```bash
   python -m utils.dereference --clear --quiet
   pytest tests/
   ```

5. If a test fails, fix `referenced/` and repeat step 4 until it passes. Do not loosen a test or schema to make data pass without asking.
6. Review `git diff referenced/statements.json`, because step 4 rewrites that file.

## Gotchas

- **Never delete records**, even unused ones, and never reuse or renumber an ID.
- **Statement fields are overwritten.** Dereferencing copies `statement_description` (as `description`), `reportedIn`, `contributions`, and `status` from each indication onto its statements. Edit the indication, not the statement. Statements that a curator deprecated are skipped.
- **Superseded and Deprecated are different:**
  - The agency replaced an indication: set the indication to `Superseded` and fill in `superseded_by`. Its statements follow on the next dereference.
  - We curated a statement incorrectly but its indication is still valid: set the statement to `Deprecated`, list a new dated contribution explaining why first, and add a corrected statement with the next index.
- **Indication status is not statement status.** `Approved` and `Accelerated` become `Active`, and `Withdrawn` becomes `Deprecated`.
- **Contributions are listed newest first** on indications and statements.
- **Indication `description` is the source's verbatim text.** Do not correct or paraphrase it. Our own wording goes in `statement_description`.
- **Presence belongs to the criterion, not the biomarker.** Propositions list `biomarker_criteria` ids. Each criterion pairs a biomarker with `present: true` or `false`, and multiple criteria are combined with AND.
- **`subjectVariant` is a placeholder** added during dereferencing, because Cat-VRS cannot yet express sets of variants. The real biomarkers are in the proposition's `biomarkers` extension.
- **Run dereference as a module.** `python utils/dereference.py` fails on relative imports.
- **`test_codings.py` needs local files.** The NCI Thesaurus and OncoTree downloads in `datasources/` are gitignored. If they are missing, download them as described in [datasources/README.md](datasources/README.md).

## Data model

```text
statements → propositions → biomarker_criteria → biomarkers → alleles, sequence_locations,
           │              │                                    genes, function_consequences,
           │              │                                    copy_changes
           │              ├ diseases
           │              └ therapies or therapy_groups → therapies
           ├ indications → documents, contributions
           ├ documents → agents, urls
           ├ contributions → agents
           └ strengths

alleles → sequence_locations → sequence_references
genes → sequence_locations
diseases, genes, therapies → codings, mappings → codings
strengths, function_consequences → codings
```

[utils/dereference.py](utils/dereference.py) has one class per table. Each declares its `foreign_keys`, and tables resolve lazily, once each.

All IDs are strings that start with a type prefix:

| Entity | Pattern | Example |
| --- | --- | --- |
| Document | `doc:{org}:{drug}[:{date}]` | `doc:fda:verzenio:2023-03-03` |
| Indication | `ind:{org}:{drug}:{n}` | `ind:fda:verzenio:0` |
| Statement | `stmt:{org}:{drug}:{n}:{m}` | `stmt:fda:verzenio:0:0` |
| Contribution | `ctrb:{contributor}:{date}:{n}` | `ctrb:vanallenlab:2024-10-30:0` |
| Proposition | `prop:vtxr:{n}` | `prop:vtxr:0` |
| Coded concept | `{type}:{system}:{code}` | `dis:ncit:C3167` |

HSE records use an HSE code (`00221`, `P00760`) in place of the drug name and letters in place of `{n}` (`a`, `b`, …): `ind:hse:00221:a`, `stmt:hse:00221:a:0`.

## Changing code or schemas

- When a record's shape changes, update `schemas/referenced/`, `schemas/dereferenced/`, `utils/dereference.py`, the tests, and the docs together.
- Import one name per line, and use trailing commas.
- Run `ruff check` and `ruff format --check` on the files you changed. `ruff check .` already reports errors on `main`, so do not fix unrelated ones.

## Read when needed

- [CONTRIBUTING.md](CONTRIBUTING.md): before creating a branch or pull request, or for the full contribution process.
- [docs/referenced-schema-draft-about.md](docs/referenced-schema-draft-about.md): when you need the meaning of a field. It is a long draft, so search for the table's heading. If it disagrees with `schemas/`, follow `schemas/`.
- [schemas/README.md](schemas/README.md): before editing a schema, or when a schema test fails.
- [tests/README.md](tests/README.md): to find which file covers a check.
- [docs/sop.md](docs/sop.md): for curation conventions, and for the legacy schema's fields.
- [.github/RELEASE_TEMPLATE.md](.github/RELEASE_TEMPLATE.md): when preparing a release, tagged `v.{YYYY}-{MM}-{DD}`.
