# User guide

For the people doing the work : running an ISMS, preparing an audit, handling an
incident, keeping a risk register honest. It is written in the vocabulary of the
job rather than of the code, and it says which screen to open and what the
platform will do in response.

If you are looking for how to install it, that is the
[technical documentation](Technical). If you are looking for the
exact rules an entity is held to, that is the
[specifications](Specs).

## Start here

| Page | What it covers |
| --- | --- |
| [Getting started](User-Guide-Getting-Started) | First run, signing in, and the shape of the interface |
| [Finding your way](User-Guide-Finding-Your-Way) | Navigation, search, the command palette, the tasks board, the calendar, saved filters |
| [The dashboard](User-Guide-Dashboard) | Reading it, and rearranging it into the one you want |
| [How records move](User-Guide-Lifecycles) | Draft, validation, archive : the governance every record runs |

## The modules

| Page | What it covers |
| --- | --- |
| [Organisational context](User-Guide-Organisational-Context) | Scopes, issues, stakeholders, objectives, SWOT, roles, activities, indicators |
| [Assets and suppliers](User-Guide-Assets) | Essential and support assets, CIA valuation, dependencies, SPOF, suppliers, contracts, certificates |
| [Compliance](User-Guide-Compliance) | Frameworks, requirements, assessments, findings, nonconformities, action plans |
| [Controls](User-Guide-Controls) | Security controls, their tests and runs, derived effectiveness, evidence, findings from failed tests |
| [Documents](User-Guide-Documents) | Policies and procedures, versions in force, review cycle, acknowledgement campaigns |
| [Training and awareness](User-Guide-Training) | Training courses, competencies, training campaigns, the competency matrix, my trainings |
| [Business continuity](User-Guide-Continuity) | Impact analyses, continuity plans and their recovery steps, exercises, activations and their log |
| [Risks](User-Guide-Risks) | ISO 27005 and EBIOS RM assessments, the register, treatment, acceptance |
| [Incidents](User-Guide-Incidents) | Events, incidents, evidence, statutory notifications, breaches, post-incident reviews |
| [Trust Center](User-Guide-Trust-Center) | Publishing your security posture, and handling document requests |
| [Reports and management review](User-Guide-Reports) | Deliverables, and the ISO 27001 clause 9.3 review |
| [Ask Cairn](User-Guide-Ask-Cairn) | The optional natural-language assistant |
| [Administration](User-Guide-Administration) | Users, groups, permissions, company settings, lifecycles, imports |

## A note on what you will see

Cairn is bilingual, and every screen adapts to your language. The screenshots in
this guide are of the English interface, populated with **Voltara Energy**, the
fictional renewable-energy operator that ships as the demo dataset. If you loaded
the sample data at first run, your instance looks like these pictures. If you
started from scratch, it will look emptier and fill up as you work.

Two things shape what *you* see, and they are worth knowing before you conclude
something is missing.

**Your permissions.** A menu entry you do not have permission to read is not
greyed out, it is absent. If a colleague describes a screen you cannot find, ask
what group they are in before assuming a bug.

**Your scopes.** Cairn filters records to the organisational perimeters you are
assigned. Two people looking at the same risk register can honestly see
different numbers, and neither is wrong. [Scopes](User-Guide-Organisational-Context#scopes)
explains the mechanism.
