# Molecular simulation

An ontology of molecular simulation: methods, models, force fields and parameters.

This repository is a knowledge cartridge for [EvoKnowledge](https://github.com/Chenghao-Wu/EvoKnowledge): an ontology, facts
and claims, each with the quote, page and paper it comes from.

## Use it

```bash
evoknowledge install Chenghao-Wu/EvoKnowledge-simulation              # or Chenghao-Wu/EvoKnowledge-simulation@v0.2.0 for a fixed version
evoknowledge serve -c cartridges/molecular-simulation          # MCP server for agents
```

## What is in here

| Path | Contents |
|---|---|
| `ontology/tbox.owl` | The ontology: classes, relations, quantities and synonyms |
| `ontology/imports/` | The ontology it is built on, with authors and licence |
| `ontology/abox.ttl` | Entities (models and simulated systems) and the relations between them |
| `shapes/`, `claim_schema` in `manifest.json` | Validation rules; the conditions and units a value needs |
| `evidence/` | Values with number, unit, conditions and evidence; the evidence for each fact; the pages that were read |
| `documents/catalog.jsonl` | The papers: title, authors, DOI and file checksum |
| `workspace/proposals/`, `workspace/releases/` | Why each term was added, with quotes, and every release |

**The papers are not here.** PDFs, their extracted text and the search index stay on each user's machine. With your
own copy of the same file, `evoknowledge ingest -c cartridges/molecular-simulation paper.pdf --doc-id doc:…` restores
reading and quote checking for that paper.

## Built on

The Atomistic Simulation Methods Ontology (ASMO). [Credits and licence](ontology/imports/README.md).

## Change it

Every change is a pull request; merging one approves it and publishes a new version.

- **Something wrong or missing?** Open an issue.
- **From a cartridge with papers:** `evoknowledge ontology draft` or `evoknowledge extract`, then
  `evoknowledge repo propose`. It opens a pull request with the changes, quotes and check results.
- **By hand:** edit on a branch, raise `version` in `manifest.json`, add an entry to `CHANGELOG.md`.

| Change | Review |
|---|---|
| Evidence, papers, synonyms | light: automatic checks and a quick look |
| Facts and claims | standard: values checked against their evidence |
| New classes, quantities, relations, links to other ontologies; changed definitions | expert |
| Changed hierarchy, domains, ranges or validation rules | strict |
| Removed or merged terms | maintainer, with a plan in `migrations/<version>.md` |

The automatic checks cover logic (OWL), shapes (SHACL), evidence records and competency questions. They cannot tell
whether the science is right. An agent that proposes a change must not merge it.

## Licence

© 2026 Wu Research Group. Licensed under [CC BY 4.0](LICENSE): you may use, share and change this cartridge if you credit
the Wu Research Group. This does not cover

- the ontology it is built on, which keeps [its own licence](ontology/imports/README.md);
- the quotes from papers, whose rights stay with their authors and publishers.
