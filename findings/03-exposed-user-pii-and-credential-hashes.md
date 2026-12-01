# 03 - Exposed User PII & Credential Hashes

- **Target:** `https://www.nitminer.com` (`trustinn` MongoDB `users` collection)
- **Severity:** High
- **Evidence:**
  - [exposed-users-dump.rtf](../evidence/data/exposed-users-dump.rtf)

## Summary

A sample dump of 10 user documents from the `trustinn` database was retrieved, containing personally identifiable information (PII), account metadata, and bcrypt password hashes.

## Observed Fields in Dump

- Full names, email addresses (including `@nitw.ac.in` institutional and `@gmail.com` personal addresses), and phone numbers
- Google OAuth IDs (`googleId`)
- Bcrypt password hashes (`$2b$10$...`, `$2b$12$...`), including the `NITMINER Administrator` (`nitminer@nitw.ac.in`) account
- Role, permission arrays, subscription status, and login/activity timestamps
