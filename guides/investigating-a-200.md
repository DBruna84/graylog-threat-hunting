# When the Door Opens: Investigating a 200 — Tier-1 Guide

Companion to *Reading a Log Entry as a Story*. That guide taught you to **skim 404s**. This one is about the opposite: what to do when the status code says **something answered**. A `200` (or `301`/`302`) on a sensitive endpoint is where a hunt stops being a skim and becomes an investigation.

> `200` is not an error — it means **OK / success**. On a boring page that's normal. On a *sensitive* path, a 200 means the attacker **got something back**. That's the alarm.

---

## The entry, as Graylog shows it

(fields alphabetical, exactly as the message panel displays them)
```
authenticated       false
client_ip           203.0.113.45
client_ip_source    CF_CONNECTING_IP
duration_ms         1731.98
is_admin_request    false
is_rest_request     true
level               6
log_type            http_request
message             GET /wp-json/wp/v2/users -> 200
remote_addr         203.0.113.45
request_method      GET
request_path        /wp-json/wp/v2/users
source              site-a.example
source_system       wordpress_http_logger
status_code         200
timestamp           2026-12-28 15:37:06.017
user_agent          Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/138.0.0.0 Safari/537.36
wp_user_id          0
```

## Read the story (same order as always)

- **1st - message:** `GET /wp-json/wp/v2/users -> 200`. The REST **user-listing** endpoint answered successfully.
- **2nd - status_code:** `200`. STOP. Something answered. **Investigate.** (On the 404 guide this is where you'd skim; here it's where you dig in.)
- **3rd - request_path:** `/wp-json/wp/v2/users` - WordPress's API endpoint that **lists user accounts.** Anonymous access to this = **username enumeration.**
- **4th - request_method:** `GET` - a read.
- **5th - client_ip:** the caller.
- **6th - authenticated / wp_user_id:** `false` / `0` - an **anonymous** caller. Nobody logged in got this data.
- **7th - user_agent:** an ordinary browser string - *claims* to be a person.
- **8th - http_referer:** none here - nothing to corroborate the "browser" claim.
- **9th - is_rest_request:** **`true`** - the one that matters most on this entry. This wasn't a page view; it was a **direct API data call**, and it **succeeded**.
- **10th - duration_ms:** `1731` (~1.7s) - slow-ish, consistent with the server actually **building and returning a real data payload** (not a quick empty 404).
- **11th - timestamp:** your correlation anchor (check your Graylog timezone before matching windows).
- **12th - housekeeping:** `source_system: wordpress_http_logger`, `level 6`, streams, etc.

**The one-sentence story:** *an anonymous caller (6th) made a successful (2nd) API call (9th) to the user-listing endpoint (3rd) - and the server handed data back.* The 200 + anonymous + sensitive-endpoint combination is the finding.

---

## How to investigate - 5 steps

**Step 1 - Confirm what actually came back.** Graylog logs the request, not the response *body*, so the log alone can't tell you what leaked. This endpoint is a **public URL - no login or server access needed** (that's the whole problem). Open it:
```
https://site-a.example/wp-json/wp/v2/users
```
or `curl -s "https://site-a.example/wp-json/wp/v2/users" | head -c 800`
- JSON array with `"name"` / `"slug"` fields -> **confirmed username disclosure.** Record which accounts (especially `id:1`, the default admin).
- `[]`, `401`, or `rest_cannot_access` -> locked down; the 200 was harmless.

**Step 2 - Scope it (pivot on TIME, not IP).** Attackers rotate IPs, so searching the single `client_ip` usually shows one line. Instead, set the time range to a few minutes around the timestamp and search:
```
source:site-a.example
```
Sort ascending and look for **sibling enumeration** in the same window - `/?author=1`, `/?author=2`, repeat hits to the users endpoint, or the same probe against your other site. One-off, or part of a sweep?

**Step 3 - Authorized or hostile? (escalate to confirm.)** You often can't tell friend from foe from the wire alone - that's by design in a blind exercise. **Do not assume it's "just a test."** Note it, scope it, and escalate per the SOC model to confirm whether it falls in a sanctioned test window. Treat it as real until confirmed otherwise.

**Step 4 - Rate the gap.** Username enumeration is usually **Medium** - it doesn't break in by itself, but it hands an attacker valid usernames, which feed brute-force / credential-stuffing. It rises to **High** when the exposed account is an **admin** (`id:1`), or when login lacks rate-limiting / lockout.

**Step 5 - Recommend the fix and define the re-test.** Recommend: block `/wp-json/wp/v2/users` for unauthenticated requests, and block the `/?author=N` redirect. Then define the proof: the same probe should return **`401` or `[]`** instead of `200`. **"Before 200 -> after 401"** is how you show the gap is closed.

---

## Golden rules for a 200

1. **The status code says it answered; the response body says what it gave up.** Always confirm the body (Step 1) before you rate severity - a 200 to `/wp-json/wp/v2/users` that returns `[]` is fine; one that returns the admin account is a finding.
2. **Anonymous + sensitive endpoint + 200 = investigate, every time.** `authenticated:false` on a successful call to a data or admin path is the pattern to chase.
3. **A 200 is the attacker's success, not yours.** On a recon sweep you skim a sea of 404s hunting the rare 200/403 - those are the plot. Don't let a 200 scroll past.

---

## One-glance: 404 vs 200

| You see… | Means | Your move |
|---|---|---|
| `404` to a sensitive path | knocked, nothing there | note the intent, skim on |
| `403` to a sensitive path | exists, but locked | pause - why is it there? |
| **`200` to a sensitive path** | **it answered - data came back** | **STOP. Confirm the body (Step 1), scope, escalate** |
| `500` | the request broke something | investigate |

**Reading order never changes** - message -> status_code -> request_path -> … -> does it add up? The status code just tells you whether you're skimming or digging.

---
*Sanitized threat-hunting lesson. Examples use documentation IP ranges and invented names; no real domains, IPs, or accounts appear.*

*Companion to "Reading a Log Entry as a Story" in this repo.*
