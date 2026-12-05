# ADR-0006: Hash passwords with PBKDF2 from the standard library

**Date**: 2026-10-30
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-10-30 is the date of the TDD evidence report, which describes the work built on this choice.

## Context
Accounts and their passwords are kept in `data/users.json`, a plain text file. Anyone who opens
the file must not be able to read a password. `auth.py` says it uses only the standard library.
`plan.md`, section 8, says the file holds salted password hashes.

## Decision
`auth.py` hashes each password with `hashlib.pbkdf2_hmac`, using SHA-256, a random 16-byte salt,
200,000 iterations and a 32-byte key. It compares hashes with `hmac.compare_digest`. The
salt and the hash are stored in hexadecimal.

## Alternatives Considered
### Alternative 1: Store the password as typed
- **Pros**: Simplest possible code.
- **Cons**: Anyone with the file can read every password.
- **Why not**: `auth.py` and `plan.md`, section 8, require hashes.

### Alternative 2: bcrypt or argon2 from a third-party package
- **Pros**: Stronger, purpose-built password hashing.
- **Cons**: An extra install.
- **Why not**: (inferred) `auth.py` keeps the app to the standard library.

### Alternative 3: A single fast hash without salt
- **Pros**: Very fast.
- **Cons**: Equal passwords give equal hashes, and fast hashes are cheap to guess against.
- **Why not**: (inferred) the salt and the iteration count are there to prevent this.

## Consequences
### Positive
- No new dependency. Each user has a separate salt.
- A failed login gives the same message for an unknown user and a wrong password
  (`manager.py`, `login`).

### Negative
- Each password check takes a noticeable moment because of the 200,000 rounds.
- The iteration count is not stored with each hash.

### Risks
- Changing `ITERATIONS` in `auth.py` makes every stored password fail to verify, because the
  old count is not saved with the hash. A change needs a migration that stores the count.
