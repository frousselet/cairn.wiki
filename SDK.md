# SDK

For whoever changes Cairn's code. Each page walks one extension point from end
to end, in the order you actually touch the files, and finishes with what the
change has to prove before it ships.

| Page | Extension point |
| --- | --- |
| [Dashboard widget](SDK-Dashboard-Widget) | Add a tile to the home dashboard |
| [Entity](SDK-Entity) | Add a domain entity, end to end : model, lifecycle, interface, API, MCP tool, seed, spec |
| [Lifecycle](SDK-Lifecycle) | Declare or change a governance lifecycle |
| [REST endpoint](SDK-REST-Endpoint) | Expose a resource on `/api/v1/` |
| [MCP tool](SDK-MCP-Tool) | Expose a capability to assistants and scripts |
| [Report](SDK-Report) | Generate a PDF, DOCX, PPTX or XLSX deliverable |
| [Assistant provider](SDK-Assistant-Provider) | Plug a different LLM backend into Ask Cairn |
| [Interface conventions](SDK-UI-Conventions) | The patterns a new screen is expected to follow |
| [UI components](SDK-UI-Components) | The component framework screens are assembled from, and the anatomy of each kind of page |
| [Usability standard](SDK-Usability-Standard) | What a screen owes to someone who has never used the product, rule by rule, and how to apply it to an entity |

## The idea to hold on to

Almost nothing in Cairn is wired by hand. A widget, a lifecycle, a permission,
an MCP tool and a URL route are all **declared in a registry** and discovered
from it. That is why adding one is short, and why forgetting to declare one is
the failure mode rather than forgetting to call it.

It is also why the [reference](Reference) can be generated : the
same registries the application reads at runtime are what the documentation
reads at build time. A registry entry you add shows up in the documentation
without you writing a line of it, and CI fails until you regenerate.

## Three rules that are not negotiable

They come up on every page, so they are stated once here.

**Every feature gets an MCP tool and a REST endpoint.** Not eventually. A
capability that exists only in the interface is one that scripts, integrations
and assistants cannot reach, and it quietly makes the API a partial view of the
platform.

**Every user-facing string is translated.** Wrapped with `_()` or `{% trans %}`,
with a French entry added in the same change. See
[internationalisation](Technical-Internationalization).

**Governance is never bypassed.** State changes go through a lifecycle
transition, permissions are checked with the declared codename, scope filtering
is applied, and history is left intact. A shortcut here is not a shortcut, it is
an audit finding.

## Before you start

Read [the architecture](Technical-Architecture) for the cross-cutting
patterns every module inherits, and get the application running with the demo
dataset ([installation](Technical-Installation)) : most of these pages
assume you can see what you changed.
