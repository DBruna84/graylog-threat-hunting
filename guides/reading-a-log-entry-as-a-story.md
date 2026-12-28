# How to Read a Log Entry as a Story — Tier-1 Guide

A single HTTP log line is a tiny story: *somebody did something to our site, and the site answered.* This guide uses a **real entry from our Graylog**, shown exactly as it appears when you click a message open, so you can follow along field-for-field on your own screen.

> **Important:** Graylog lists the fields **alphabetically** (`authenticated` at the top, `wp_user_id` at the bottom). That is **not** the order that tells the story. Below is the exact entry as Graylog shows it — then the order to actually *read* it in.

---

## The entry, exactly as Graylog shows it

**Message ID:** `ab03f930-0245-11f2-8f92-9694c7553999`

**Left panel (routing metadata):**
- **Timestamp:** 2026-12-27 17:34:24.528
- **Received by:** WordPress GELF HTTP (all sites) on `graylog-01 / server`
- **Stored in index:** graylog_0
- **Routed into streams:** site-a WordPress · Default Stream · WordPress HTTP Requests

**Fields (alphabetical, as Graylog displays them):**
```
authenticated       false
client_ip           198.51.100.34
client_ip_source    CF_CONNECTING_IP
duration_ms         819.4
http_referer        http://site-a.example/phpmyadmin/
is_admin_request    false
is_rest_request     false
level               4
log_type            http_request
message             GET /phpmyadmin/ -> 404
remote_addr         198.51.100.34
request_method      GET
request_path        /phpmyadmin/
source              site-a.example
source_system       wordpress_http_logger
status_code         404
timestamp           2026-12-27 17:34:24.528
user_agent          Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/141.0.0.0 Safari/537.36
wp_user_id          0
```

**Don't read it alphabetically. Read it in the order below.**

---

## The 3-second triage (jump to these first)

**1st — `message`.** The headline: method + path + result in one line → `GET /phpmyadmin/ -> 404`. You know the gist before anything else.

**2nd — `status_code`.** Your highlighter. It decides how hard you read the rest:
- `404` / `400` → the knock hit nothing. Usually skim.
- `403` → it EXISTS but is locked. Pause.
- `200` / `301` / `302` → something ANSWERED. Stop and investigate.
- `500` → the request broke something. Investigate.

Here it's `404` — nothing was there. Good outcome. We keep reading to understand *intent*, because a 404 to a sensitive path still tells a story.

**3rd — `request_path`.** WHAT they wanted → `/phpmyadmin/`, a database-admin console. That's a classic probe target. Boring paths (`/about/`) vs. loaded ones (`/phpmyadmin/`, `/.env`, `/wp-config.php.bak`, `/.git/config`) are the difference between a visitor and someone "looking for a way in."

> After these three you have the plot: *"Someone went looking for a database panel and found nothing."* Everything else is character and motive.

---

## The full read (who, how, and does it add up)

**4th — `request_method`.** `GET` = reading/looking (low stakes). `POST` = submitting (login/form). `PUT`/`DELETE` = trying to change things (should never succeed on us). Here: `GET` — a look, not a change.

**5th — `client_ip` + `client_ip_source`.** WHO/WHERE → `198.51.100.34`. `client_ip_source: CF_CONNECTING_IP` tells you **how we obtained that IP** — the logger read it from Cloudflare's `CF-Connecting-IP` header rather than the raw socket. `remote_addr` (further down) shows `198.51.100.34` too — here the two match.

**6th — `authenticated` + `wp_user_id`.** Were they one of us? `false` and `0` = an **anonymous outsider**, not a logged-in user. (A non-zero `wp_user_id` would mean a real account did this — a different, usually more serious, story.)

**7th — `user_agent`.** Their claimed identity — a *claim*, not a fact → `Chrome/141 on Windows`. Read it with suspicion:
- A tool name (`sqlmap`, `Nikto`, `curl`, `python-requests`) = openly automated.
- A normal browser string (like this one) = *claims* to be a person.
- Cross-check against behavior (step 8).

**8th — `http_referer`.** Their claimed origin → `http://site-a.example/phpmyadmin/`. This points at the *same non-existent page being requested* — you cannot have clicked a link *from* a page that returns 404. That self-referential referer is a **scanner tell**: automated tools auto-fill it. So the "ordinary Chrome user" story doesn't hold up.

**9th — `is_admin_request` + `is_rest_request`.** WHICH surface → both `false` = a plain public URL, not the dashboard (`wp-admin`) or the API (`wp-json`). (Either being `true` raises the stakes.)

**10th — `duration_ms`.** How long the server worked → `819.4` ms. A little slow for a 404 but normal for WordPress (the 404 still renders the theme). Watch for extremes: very long can mean heavy processing; a run of identical fast times can mean automation.

**11th — `timestamp`.** WHEN → `2026-12-27 17:34:24.528`. Your anchor for correlation. **Graylog shows this in the timezone set in your Graylog profile — confirm whether your instance displays ET or UTC before matching a timestamp to a known test-run window, or you'll be hours off.**

**12th — the housekeeping + routing.** `source: site-a.example` (which site), `source_system: wordpress_http_logger` (our on-site camera), `log_type: http_request`, `level: 4` (ordinary/informational), `remote_addr` (raw connection address). The left panel's **Routed into streams** (site-a WordPress, WordPress HTTP Requests) tells you which streams this landed in — useful when you're deciding where to hunt next.

---

## The last step: does the story add up?

Say the whole thing in one sentence, then check whether the pieces agree:

> *"An anonymous outsider (6th), claiming to be an ordinary Chrome browser (7th) but with a scanner-style self-referential referer (8th), did a GET (4th) for a database-admin panel (3rd) on our public site (9th), and got a 404 (2nd)."*

The pieces **disagree** in a telling way: the user-agent says "human," the referer and target path say "automated recon." When the claimed identity and the behavior don't match, **trust the behavior.** This was automated probing, and our controls handled it (404, unauthenticated, nothing exposed).

---

## One-glance reading order

| Read # | Field (Graylog lists these alphabetically) | Question it answers | Look harder if… |
|---|---|---|---|
| 1 | message | What happened, in one line | — |
| 2 | status_code | Did it succeed? | 200 / 301 / 403 / 500 |
| 3 | request_path | What did they want? | sensitive path (.env, phpmyadmin, config, .git) |
| 4 | request_method | Read or change? | POST / PUT / DELETE |
| 5 | client_ip (+ client_ip_source) | Who / where from? | known-bad IP |
| 6 | authenticated / wp_user_id | Outsider or insider? | authenticated=true on something odd |
| 7 | user_agent | Claimed identity | tool names, or UA that contradicts behavior |
| 8 | http_referer | Claimed origin | self-referential, absent, or off-site |
| 9 | is_admin_request / is_rest_request | Which surface? | admin or REST = higher stakes |
| 10 | duration_ms | How long? | very slow, or suspiciously uniform |
| 11 | timestamp | When? (check your TZ) | matches/doesn't match a known run window |
| 12 | source, source_system, level, remote_addr, streams | Who logged it, how serious, where it routed | high level, unexpected source |

**Golden rule:** the browser headers (user_agent, http_referer) are what the visitor *chose to tell you*; the path, method, status, and timing are what *actually happened*. When they disagree, believe the behavior.

---
*Sanitized threat-hunting lesson. Examples use documentation IP ranges and invented names; no real domains, IPs, or accounts appear.*
