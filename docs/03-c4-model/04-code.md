# C4 Level 4: Code, core domain model

This diagram shows the core domain classes in `models.py`, with only the attributes and methods
that the code defines. It is for developers. It is drawn only for the domain model because the
other code is mostly functions.

```mermaid
classDiagram
    class Product {
        +str product_id
        +str name
        +str name_bn
        +str unit
        +str category
        +float reference_price
        +bool perishable
        +percent_over_reference(price)
        +spike_thresholds(settings)
    }
    class PerishableProduct {
        +spike_thresholds(settings) looser limits
    }
    class PriceRecord {
        +str record_id
        +str product_id
        +str market
        +str date
        +float price
        +str added_by
    }
    class User {
        +str username
        +str role
        +str salt
        +str password_hash
        +str created_at
        +str last_login
        +can_edit(record)
        +can_delete(record)
        +can_manage()
    }
    class Admin {
        +can_edit(record) always true
        +can_delete(record) always true
        +can_manage() always true
    }
    Product <|-- PerishableProduct
    User <|-- Admin
    Product "1" <-- "*" PriceRecord : priced as
    User "1" <-- "*" PriceRecord : added by
```

## Elements

| Element | Type | Responsibility |
|---------|------|----------------|
| Product | Class | A catalogue item with its unit, category and optional reference price. Gives the percent over the reference price and the alert limits |
| PerishableProduct | Class | A product that spoils quickly. It has looser alert limits |
| PriceRecord | Class | One logged price, with its market, date and the user who logged it |
| User | Class | An account with a role. A Member can edit only their own records and cannot manage anything |
| Admin | Class | A User with the Admin role. Can edit, delete and manage everything |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| PerishableProduct | Product | Inherits the product fields and overrides the alert limits | Inheritance |
| Admin | User | Inherits the account fields and overrides the permission methods | Inheritance |
| PriceRecord | Product | Is a price of a product (matched by `product_id`) | Reference by ID |
| PriceRecord | User | Was added by a user (matched by `added_by`) | Reference by name |

Passwords are stored only as a salt and a hash. Their values are not part of this model.

**Evidence:** `models.py`, `auth.py`, `storage.py` (`Storage` builds these classes from rows)
