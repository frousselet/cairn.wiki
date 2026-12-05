# Module specifications

This directory is the single source of truth for what each Cairn module does and how it is structured. It replaces the historical `features_spec/M0-M4` monolithic files: each entity now lives in its own file so a feature change touches a focused doc instead of grepping a 60 KB markdown.

## Modules

| Module | Covers |
| --- | --- |
| [Module 0 : accounts](Specs-M0-Accounts) | Users, groups, permissions, authentication, onboarding |
| [Module 1 : context](Specs-M1-Context) | Scopes, issues, stakeholders, objectives, SWOT, roles, activities, indicators |
| [Module 2 : assets](Specs-M2-Assets) | Essential and support assets, groups, sites, suppliers, contracts, certificates |
| [Module 3 : compliance](Specs-M3-Compliance) | Frameworks, sections, requirements, assessments, findings, mappings, action plans |
| [Module 4 : risks](Specs-M4-Risks) | Risk assessment, threats, vulnerabilities, risks, treatment, acceptance |
| [Module 4 bis : EBIOS RM](Specs-M4-Risks-EBIOS-RM) | The ANSSI v1.5 workshops, W0 to W5 |
| [Module 5 : Trust Center](Specs-M5-Trust-Center) | The public curation layer : certifications, subprocessors, measures, documents |
| [Module 6 : incidents](Specs-M6-Incidents) | Events, incidents, evidence and custody, notification obligations and filings, breaches, post-incident reviews |
| [Module 7 : documents](Specs-M7-Documents) | Policies, procedures, standards and charters : versions, approval, review cycle, acknowledgement campaigns |
| [Module 8 : controls](Specs-M8-Controls) | Security controls, their links to requirements, risks and assets, effectiveness tests, runs and evidence |
| [Module 9 : training](Specs-M9-Training) | Course catalogue, competencies by role, training campaigns and completions, CSV import, the competency matrix |
| [Module 10 : continuity](Specs-M10-Continuity) | Business impact analyses, continuity and recovery plans, exercises, plan activations and their log |
| [Management review](Specs-Management-Review) | The ISO 27001 clause 9.3 entities |
| [Assistant](Specs-Assistant) | Ask Cairn : the optional question mode and its pluggable provider |
| [MCP server](Specs-MCP) | The agent skills the MCP server publishes |

## Cross-cutting specifications

These are not a module. They specify the platform-wide behaviours every module
inherits, which is why a change to one of them is a change to all of them.

| Specification | Covers |
| --- | --- |
| [Lifecycle governance](Specs-Governance-Workflow) | The governance contract : steps, transitions, what a step decides |
| [Lifecycle engine](Specs-Governance-Lifecycle) | The engine internals behind that contract |
| [Dashboard](Specs-Governance-Dashboard) | The configurable widget dashboard |
| [History](Specs-Governance-History) | The audit-trail framework |
| [Kanban](Specs-Governance-Kanban) | The unified tasks board |
| [Words](Specs-Governance-Words) | The glossary shown in the application, the help of every page, and what holds the French catalogue |

Each module directory contains:

- a `README.md` : module overview, business rules (`RG-*`, `RS-*`), API base path, permission codenames, cross-cutting concerns (notifications, UI principles);
- one `<entity>.md` per domain entity : model fields, validation, lifecycle, references back to the module's business rules.

## Conventions

- File names are **kebab-case** of the entity name (`essential-asset.md`, not `EssentialAsset.md`).
- Entity headers are H1; field tables follow the convention `| Field | Type | Constraints | Description |`.
- Cross-references between entities use relative links: `[Objective](objective.md)`.
- Business rules keep their original identifier (`RG-01`, `RS-04`, etc.) so legacy commit messages and code comments stay searchable. Rules retired by a later decision are kept as struck-through entries with a reason : see `m1-context/README.md` for an example.
- Enums and choice lists are reproduced verbatim from the model so the doc is grep-able against the code.

## Relationship with the code

The doc references models by their Django class name (e.g. `Indicator`, `ComplianceAssessment`) and points at the importable path (`context.models.indicator.Indicator`) at the top of each entity file. The doc is updated in the same commit as the model change : there is no separate "spec PR" step.

When the implementation diverges from a documented intent, the doc is updated rather than the code being rolled back, unless the divergence is a bug. Document the rationale in the doc itself or in `CHANGELOG.md`.
