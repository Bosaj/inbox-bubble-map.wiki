# 2. Roadmap

- [x] v0.1 — sender aggregation table, mbox import + Gmail metadata connect — #1
- [x] v0.2 — force-directed bubble graph — #2
- [x] v0.3 — unsubscribe links, Gmail search for bulk archive, cleanup list + CSV — #3 (released as v0.3.0)
- [x] v0.4 — live physics map, any provider (IMAP relay + Outlook sign-in), insights, Gmail/Sieve filter exports, map PNG — #4, #7–#10 (released as v0.4.0)

- [x] v0.6 — premium design with company logos, colour classes and filters, free placement, group selection — #12–#14 (released as v0.6.0)
- [x] v0.7 — read and act on mail (archive, trash, spam, mark read, bulk clean), RFC 8058 one-click unsubscribe relay, Arabic and French UI, Google sign-in on — #5, #17–#20 (released as v0.7.0)
- [x] v0.8 — stay signed in (server OAuth + sealed cookie), on-device cache, incremental Gmail sync, account menu — #27 (released as v0.8.0)
- [x] v0.9 — whole-mailbox backfill, Outlook stays signed in, Microsoft sign-in on — #22, #29 (released as v0.9.0)
- [x] v0.10 — installable PWA, listen to an email, font preload (Lighthouse 95–100) — #31 (released as v0.10.0–v0.10.1)

## Next
- Google verification of the restricted `gmail.modify` scope, so Gmail sign-in works for everyone, not only test users.

## Notes for contributors / LLM agents
- Keep it client-side. Fetch bodies only on open, change mail only after a confirmation, never delete permanently.
- Every string goes into all three languages in `src/i18n.tsx`.
- Do not add map colours beyond the three categories.
