# GamezLaw build rules

Read this before changing the app. These rules come from real failures, and each one says why.

## C1 — No client ever disappears quietly (v295, 2026-12-02)

**The Clients list shows every non-closed client.** The only exception is a filter Mario turns on himself in the current session: a search, a letter, or "Hide no open case." Filters reset when the app reloads. Nothing hides a client by default: no "clean-up" pass, no "live cases only" view, no status rule.

Dashboard cards, briefings and check lists (discovery, Axon, portal, status) may narrow to live cases. **The Clients list may not.**

Why: on 2026-09-11 the list went blank because of an autofilled search box. On 2026-12-01, v293 hid 43 open files by default, three of them with past-due balances. No data was lost either time, both times it looked like it was, and both times Mario caught it, not the build.

Enforced in code, so it doesn't depend on anyone remembering:

- `_v295Tripwire`: every time the list draws, it recounts from scratch who should be on screen. If fewer are shown and Mario didn't ask for that, a red bar appears.
- `_v295RosterCheck`: after every full load, any client that was in the active roster last time and is now gone gets looked up in the database. If the record no longer exists, and `_v295Tombstone` shows it wasn't deliberately deleted, a red alert names the client and offers this device's copy as a download.

**Any build that touches client filtering, loading or saving must leave both guards passing.** Test it on real data: count the non-closed clients, open the Clients list, and confirm the counts match.

## C2 — Check every save

`saveData()` and `saveClient()` return `false` when the load guard blocks them, for example when the tab hasn't finished its full load. A change that is only in memory is not saved. After any scripted or bulk change, confirm it by reading the record back from the database (`_fbDb.ref(...).once('value')`), not from `appData`.

## Shipping

- Bump `APP_VERSION` and the `<title>` together.
- Upload `index.html` (and the versioned copy) to `main`, wait for the Pages deploy, hard-reload, and confirm `APP_VERSION` in the live app before saying it shipped.
