# Reference

The exhaustive, mechanical listings : every endpoint, every MCP tool, every
permission, every lifecycle step, every environment variable. Look things up
here; understand them in the [specifications](Specs) or the
[technical documentation](Technical).

## Hand-written

| Page | Contents |
| --- | --- |
| [REST API](Reference-REST-API) | Base paths, authentication, conventions, the error contract, module-specific rules |
| [MCP server](Reference-MCP-Server) | Transport, OAuth 2.0, the protocol, the CRUD pattern |

## Generated pages

Everything below is rendered from the code by
`python manage.py generate_docs`, and CI fails when one is stale. **Do not edit
them** : each carries a do-not-edit banner naming its source, and an edit is
reverted by the next run. Change the code and regenerate.

| Page | Rendered from |
| --- | --- |
| [REST endpoints](Reference-Generated-REST-Endpoints) | Django's URL resolver |
| [MCP tools](Reference-Generated-MCP-Tools) | The MCP tool registry |
| [Permissions](Reference-Generated-Permissions) | `PERMISSION_REGISTRY` and `SYSTEM_GROUPS` |
| [Lifecycles](Reference-Generated-Lifecycles) | The lifecycle registry |
| [Dashboard widgets](Reference-Generated-Dashboard-Widgets) | `DASHBOARD_WIDGETS` |
| [Models](Reference-Generated-Models) | The Django model registry |
| [Environment variables](Reference-Generated-Settings) | The settings modules, cross-checked against `.env.example` |
| [Management commands](Reference-Generated-Management-Commands) | The management-command registry |

Per-module MCP parameter tables live alongside the index :
[context](Reference-Generated-MCP-Tools-Context),
[assets](Reference-Generated-MCP-Tools-Assets),
[compliance](Reference-Generated-MCP-Tools-Compliance),
[risks](Reference-Generated-MCP-Tools-Risks),
[incidents](Reference-Generated-MCP-Tools-Incidents),
[reports](Reference-Generated-MCP-Tools-Reports),
[trust center](Reference-Generated-MCP-Tools-Trust-Center),
[system](Reference-Generated-MCP-Tools-System),
[general](Reference-Generated-MCP-Tools-General).

## Why these are generated

A reference is the part of documentation most likely to drift and least likely
to be noticed drifting, because nobody reads it end to end : they look up one
row and trust it. Deriving these pages from the registries the application
itself reads means they cannot describe a permission that does not exist or miss
an endpoint that does.

The mechanism is described in
[technical/documentation.md](Technical-Documentation).
