# Firestore Security Specification - PromptForge AI

## 1. Data Invariants

- **Users**:
  - A user profile must have a valid UID matching their Auth UID.
  - Email must be provided and valid.
  - `createdAt` is immutable after creation.
- **Projects**:
  - Every project must belong to an existing user (Identity Integrity).
  - `userId` must match the Auth UID of the creator.
  - `name` and `prompt` are mandatory and size-limited.
  - `createdAt` is immutable; `updatedAt` must be set to server time on every write.
  - Only the owner can modify or delete a project.
  - Public projects can be read by anyone signed in, but private ones only by the owner.
- **History**:
  - History entries are immutable and must reference a valid project owned by the user.

## 2. The "Dirty Dozen" Payloads (Red Team Test Cases)

| ID | Target | Description | Payload Snippet | Expected |
|----|--------|-------------|-----------------|----------|
| D1 | users | Spoof Auth UID | `{ uid: "other_uid", ... }` | DENY |
| D2 | projects | Anonymous Write | (No Auth) | DENY |
| D3 | projects | Shadow Fields | `{ ..., admin: true }` | DENY |
| D4 | projects | ID Poisoning | Path: `/projects/LARGE_JUNK_STTRING...` | DENY |
| D5 | projects | PII Leak | Get `/projects/id` as non-owner (private) | DENY |
| D6 | projects | Privilege Escalation | Update `userId` to someone else | DENY |
| D7 | projects | Immortal Field Bypass | Update `createdAt` | DENY |
| D8 | projects | Resource Exhaustion | `{ name: "A".repeat(1000) }` | DENY |
| D9 | projects | Orphaned Record | Create project with non-existent `userId` | DENY |
| D10| projects | Query Scraping | List all projects without filtering by owner | DENY |
| D11| projects | Temporal Fraud | Set `updatedAt` to a past date | DENY |
| D12| history | Relational Bypass | Create history for a project you don't own | DENY |

## 3. Test Runner (Draft)

```typescript
// firestore.rules.test.ts
// This file would contain the unit tests for the rules.
// For the purpose of this environment, we will rely on manual verification
// through the application and linting.
```
