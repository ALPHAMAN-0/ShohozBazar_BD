---
status: accepted
date: 2026-10-30
decision-makers: project maintainers
---

# Hash passwords with PBKDF2 from the standard library

## Context and Problem Statement

Accounts and their passwords are kept in `data/users.json`, a plain text file. Anyone who opens the file must not be able to read a password. `plan.md`, section 8, says the file holds salted password hashes. Which hashing method should `auth.py` use?

## Decision Drivers

* A password is never stored or compared in plain text (NFR-03)
* No new dependency
* Equal passwords must not give equal hashes

## Considered Options

* PBKDF2-HMAC-SHA256 from the standard library `hashlib`, with a random salt
* Store the password as typed
* bcrypt or argon2 from a third-party package
* A single fast hash without a salt

## Decision Outcome

Chosen option: "PBKDF2-HMAC-SHA256 from the standard library", because `auth.py` hashes each password with `hashlib.pbkdf2_hmac`, using SHA-256, a random 16-byte salt, 200,000 iterations and a 32-byte key. It compares hashes with `hmac.compare_digest`, and it needs no new package.

### Consequences

* Good, because there is no new dependency, and each user has a separate salt.
* Good, because a failed login gives the same message for an unknown user and for a wrong password (`manager.py`, `login`).
* Bad, because each password check takes a noticeable moment, because of the 200,000 rounds.
* Bad, because the iteration count is not stored with each hash.

### Confirmation

`auth.py` defines `ITERATIONS`, `SALT_BYTES` and `KEY_LENGTH`, and `tests/test_auth.py` checks the hashing. `tests/test_manager.py` checks that a stored password is never equal to the typed one.

## Pros and Cons of the Options

### Store the password as typed

* Good, because it is the simplest code.
* Bad, because anyone with the file can read every password.

### bcrypt or argon2 from a third-party package

* Good, because they are stronger hashing functions made for passwords.
* Bad, because they need an extra install (inferred as the reason it was not chosen).

### A single fast hash without a salt

* Good, because it is very fast.
* Bad, because equal passwords give equal hashes, and fast hashes are cheap to guess against (inferred as the reason it was not chosen).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `auth.py`, `manager.py`, `tests/test_auth.py`, `plan.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The earliest evidence is the first commit that adds `auth.py` (`ecadbe4`, 2026-10-30).

Risk: changing `ITERATIONS` in `auth.py` makes every stored password fail to verify, because the old count is not saved with the hash. A change needs a migration that stores the count with each hash. See [ADR-0007](0007-save-data-files-by-replacing-them.md) for how the file is written.
