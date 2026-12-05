# C4 Level 1: System Context, BazarWatch BD

This diagram shows the app as one box, the two kinds of user who work with it, and the
reference price list that the Admin copies into it by hand. It is for everyone.

```mermaid
flowchart TB
    admin(["<b>Admin</b><br/>[Person]<br/>Manages users, products, markets, settings and alert thresholds"])
    member(["<b>Member</b><br/>[Person]<br/>Logs prices, searches records and plans the weekly basket"])
    app["<b>BazarWatch BD</b><br/>[Software System]<br/>Flags unusual prices, finds the cheapest market and plans a basket against a budget"]
    tcb["<b>TCB Price List</b><br/>[External System]<br/>Daily reference prices, published by the Trading Corporation of Bangladesh"]

    admin -->|"Manages the app using<br/>[Tk window]"| app
    member -->|"Logs prices and plans the basket using<br/>[Tk window]"| app
    tcb -.->|"Reference prices typed in by the Admin<br/>(inferred: no network link)"| app

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class admin,member c4person
    class app c4system
    class tcb c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Admin | Person | Desktop window | Manages users, products, markets, settings and the alert thresholds |
| Member | Person | Desktop window | Logs prices, edits their own records and plans their own basket |
| BazarWatch BD | Software System | Python and Tkinter | Labels prices Normal, Watch or Spike, finds the cheapest market and plans the basket |
| TCB Price List | External System | Printed or published list, copied by hand | The source of the reference prices. The app does not connect to it |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Admin | BazarWatch BD | Manages users, products, markets and settings | Tk window |
| Member | BazarWatch BD | Logs prices, searches records and plans the basket | Tk window |
| TCB Price List | BazarWatch BD | Reference prices are typed in by the Admin (no import exists) | Manual entry |

**Evidence:** `README.md`, `config.py` (`DEFAULT_PRODUCTS`, reference prices start empty), `plan.md`, section 4
