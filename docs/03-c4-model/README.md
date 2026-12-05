# C4 model

The C4 model (https://c4model.com) shows a software architecture as a set of maps at different
zoom levels. Each level answers a different question, from "what is the system for?" to "how is
one class built?".

| Level | Diagram | Page | Shows | Audience |
|-------|---------|------|-------|----------|
| 1 | System Context | [01-system-context.md](01-system-context.md) | The system as one box, its users and the external sources it depends on | Everyone |
| 2 | Container | [02-container.md](02-container.md) | The parts that run or store data separately, and how they talk | Technical people |
| 3 | Component | [03-component.md](03-component.md) | The main parts inside the desktop app | Developers |
| 4 | Code | [04-code.md](04-code.md) | The core domain model (products, records, users) | Developers |
| + | Deployment | [05-deployment.md](05-deployment.md) | Where the parts run on a user's computer | Developers, operators |

The diagrams on these pages are the single source. [arc42](../02-arc42/README.md) links here
instead of copying them.

## Legend

The legend uses the same colours on every diagram:

```mermaid
flowchart LR
    p(["<b>Person</b><br/>[Person]"])
    s["<b>Software system</b><br/>[Software System]"]
    c["<b>Container</b><br/>[Container]"]
    k["<b>Component</b><br/>[Component]"]
    x["<b>External system</b><br/>[External System]"]
    d[("<b>Data store</b><br/>[Container]")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase, then the protocol or technology in
   brackets.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements. Larger areas are split.
5. The same names are used on every level, in arc42, in the ADRs and in the RTM. The names are
   listed in the page for each level.
6. Only what exists is drawn. Every element and arrow is backed by code, configuration or the
   README. Behaviour that comes from the platform (for example the operating system writing a file)
   is marked `(inferred)`.

## Names used on every page

| Name | Kind | Source |
|------|------|--------|
| Admin | Person (role) | `models.py`, class `Admin` |
| Member | Person (role) | `models.py`, class `User` with role `member` |
| BazarWatch BD | Software System | `README.md` |
| Desktop App | Container: Python 3.10+ and Tkinter | `main.py`, `gui/` and the core modules |
| Sample Data Generator | Container: Python script | `generate_sample_data.py` |
| Data Folder | Container: UTF-8 JSON and CSV files | `config.py`, `data/` |
| Reports Folder | Container: UTF-8 text files | `reports.py` |
| Error Log | Container: plain text file | `gui/widgets.py` |
| TCB Price List | External System, read by hand | `config.py` |
| Entry Point | Component | `main.py` |
| Tk Interface | Component | `gui/` |
| Manager | Component (`BazarManager`) | `manager.py` |
| Analytics | Component | `analytics.py` |
| Report Builder | Component | `reports.py` |
| Validators | Component | `validators.py` |
| Auth | Component | `auth.py` |
| Models | Component | `models.py` |
| Storage | Component | `storage.py` |
| Config | Component | `config.py` |

The test suite (`tests/`) and the plan check (`verify_plan.py`) run during development. They are
not part of the running app, so they are not drawn here. See [arc42 section 5](../02-arc42/05-building-block-view.md).

**Evidence:** `README.md`, `main.py`, `generate_sample_data.py`, `config.py`, `gui/widgets.py`
