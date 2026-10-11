# 1. Architecture

Client-side React + Vite app. Server code is limited to stateless Vercel Functions: the IMAP relay (`api/imap.ts`) for app-password providers, the RFC 8058 one-click unsubscribe relay (`api/unsubscribe.ts`) and the logo proxy (`api/logo.ts`). No analytics; only the theme and language choices are saved.

## Data flow
1. **Import.** One of: a `.mbox`/`.eml` file streamed in a Web Worker; the Gmail API (`gmail.modify`); Microsoft Graph (`Mail.ReadWrite`, MSAL v5 popup with the `redirect.html` bridge and silent refresh); or the `/api/imap` relay for app-password providers.
2. **Headers to `MessageMeta`.** From, Date, Subject, List-Unsubscribe(-Post), List-Id, Precedence and Gmail labels (`headers.ts`).
3. **Aggregate.** Messages are grouped by company (root domain) or by address. Each sender gets a count, unread count, first/last seen, a category (bulk, automated or people), unsubscribe targets and recent subjects (`aggregate.ts`).
4. **Layout.** A deterministic d3-force simulation runs synchronously (`layout.ts`). The radial force uses log(days since last message), collision keeps bubbles apart and a weak sector force groups the categories.
5. **UI.** Live physics map (continuous d3-force + drift, DOM updates per tick, drag & fling, pop animation), side panel with insights and activity chart, sortable table, cleanup list, exports (CSV, Gmail filters, Sieve, PNG).
6. **Act.** A `Mailbox` (`mailbox.ts`; Gmail, Outlook, IMAP or demo) lists a sender's messages, opens one body on demand, and applies confirmed actions (read/unread, archive, trash, spam). `applyToMessages` updates the loaded headers so the map redraws and emptied senders pop.
7. **Language.** `i18n.tsx` holds English, French and Arabic strings; Arabic switches the document to `dir="rtl"`.

## Accounts and sync
- **Stay signed in (Gmail).** `/api/google/login` starts the OAuth code flow with PKCE; `/api/google/callback` exchanges the code and seals the refresh token (AES-256-GCM, key via HKDF from `SESSION_SECRET` or `GOOGLE_CLIENT_SECRET`) into an httpOnly, Secure, SameSite=Lax cookie scoped to `/api/google`. `/api/google/session` returns status (GET), a short-lived access token (POST, same-origin) or logs out by revoking at Google (DELETE). No server-side storage.
- **Cache.** `src/lib/store.ts` keeps the signed-in mailbox's headers plus the Gmail `historyId` in IndexedDB (memory fallback). The map renders from it instantly.
- **Incremental sync.** `gmailChanges()` reads `users.history.list` since the checkpoint; `foldHistory()` turns it into adds / removals / label changes; `applyChanges()` merges into the cache. A 404 checkpoint triggers a full rebuild.
- **Fallback.** Without `GOOGLE_CLIENT_SECRET`, Google sign-in uses the GIS popup for the current tab; cache and sync still work.

## Display
- Colour modes: type (3 validated categorical hues), unread rate and last seen (single-hue sequential ramps), can-unsubscribe (2 classes).
- Layouts: Orbit (radial recency), Clusters (anchors per type), Free (collide + drift only). Dragged bubbles stay pinned; groups move together.
- Logos come through `/api/logo`, a same-origin proxy with fixed sources and a 30-day CDN cache.

## Privacy model
- The map uses headers only. A body is fetched only when the user opens that message, and shown in a sandboxed iframe with `default-src 'none'; img-src data: cid:` so remote content and scripts never run. Nothing is stored.
- The IMAP relay is stateless: port 993/TLS only, SSRF guard with pinned DNS result, same-origin, strict validation, separate rate limits for reads and actions, failed-login lockout, never logs credentials or mail. Trash/archive use special-use folders; nothing is expunged.
- The unsubscribe relay only POSTs `List-Unsubscribe=One-Click` to public https URLs on 443, pinned to the checked address, without cookies, referrer or redirects.
- The Gmail token lives in memory only. Requests go straight from the browser to `gmail.googleapis.com`.
- Unsubscribe URLs come from the emails and are used only after the user confirms. Only `https:` and `mailto:` links are accepted.
- Vercel serves a strict CSP: same-origin scripts, plus Google Identity Services only when Gmail connect is used.

## Why three colours
The bubble map is an all-pairs chart (any bubble can sit next to any other). Validation showed three hues are the most that stay distinguishable for colour-blind readers too. Filters, labels and the table view carry the rest.
