# Python for Backend Engineers: Habits That Keep Production Code Clean

After 8+ years of writing Python for enterprise applications, I've learned that the language rarely causes problems — **how we structure code** does. These are the habits I rely on every day.

## 1. Use type hints everywhere

Type hints document intent, catch bugs early with **mypy**, and power frameworks like FastAPI and Pydantic.

~~~python
from decimal import Decimal

def calculate_invoice_total(amounts: list[Decimal], tax_rate: Decimal) -> Decimal:
    subtotal = sum(amounts, Decimal("0"))
    return (subtotal * (1 + tax_rate)).quantize(Decimal("0.01"))
~~~

> 💡 For money, always use **Decimal**, never float. 0.1 + 0.2 is not 0.3 in floating point.

## 2. Model data with dataclasses or Pydantic

Passing raw dicts around makes code fragile. Give your data a shape.

~~~python
from dataclasses import dataclass
from datetime import date
from decimal import Decimal

@dataclass(frozen=True)
class Invoice:
    invoice_id: str
    vendor_id: str
    amount: Decimal
    due_date: date
~~~

## 3. Keep business logic out of views

A clean layout I use for most services:

~~~text
app/
├── api/          # routes / views – thin, only HTTP concerns
├── services/     # business logic – pure Python, easy to test
├── repositories/ # database access
├── models/       # ORM / schema definitions
└── core/         # config, logging, security
~~~

Views call services, services call repositories. Each layer can be tested on its own.

## 4. Handle errors explicitly

~~~python
class VendorNotFoundError(Exception):
    """Raised when a vendor does not exist."""

def get_vendor(vendor_id: str) -> Vendor:
    vendor = repo.find(vendor_id)
    if vendor is None:
        raise VendorNotFoundError(vendor_id)
    return vendor
~~~

Custom exceptions make failures readable and let the API layer map them to the right HTTP status.

## 5. Log with context, not print()

~~~python
import logging

logger = logging.getLogger(__name__)
logger.info("Payment processed", extra={"invoice_id": inv.invoice_id, "amount": str(inv.amount)})
~~~

Structured logs are searchable in CloudWatch and save hours during production incidents.

## 6. Use generators for large data

~~~python
def read_rows(path: str):
    with open(path) as f:
        for line in f:
            yield line.rstrip("\n").split(",")
~~~

Processing a large reconciliation file line by line keeps memory flat.

## 7. Manage dependencies properly

- Pin versions in **requirements.txt** or **pyproject.toml**
- Use a virtual environment per project
- Run **ruff** / **black** for linting and formatting, and **pytest** for tests

## Key takeaways

| Habit | Why it matters |
|-------|----------------|
| Type hints | Fewer runtime bugs, better tooling |
| Layered structure | Testable, maintainable code |
| Explicit exceptions | Clear failures, correct API responses |
| Structured logging | Faster debugging in production |

---
*Part of my [Backend Engineering Notes](./README.md) series.*
