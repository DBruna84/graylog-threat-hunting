# WordPress Threat Hunting in Graylog: Queries and Lessons

A practical guide to hunting in WordPress logs with Graylog, written while learning it hands-on.

> **All data in this guide is fictional.** IP addresses come from the ranges reserved for documentation (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`). Site and account names are invented. No real organization's logs, users or findings appear in the text.
>
> The screenshots come from a real lab environment, published with permission. IPs, domains, usernames, user agents and site-specific paths are covered with solid black boxes.

---

## More in this repo

**Guides — how to read logs like an analyst**
- [Reading a log entry as a story](guides/reading-a-log-entry-as-a-story.md) — read a single entry in the order that tells the story; skim the 404s.
- [Investigating a 200](guides/investigating-a-200.md) — the companion: what to do when a sensitive endpoint answers `200`. Stop and dig in.

**Findings — confirmed issues, with detection + fix**
- [A01: WordPress REST user enumeration](findings/a01-user-enumeration.md) — the log signature, the Graylog detection query, remediation, and the `200 → 401` re-test.

---

## The setup

Two WordPress sites send two kinds of logs to Graylog:

| Log type | How to find it | Useful fields |
|---|---|---|
| Web requests | `log_type:http_request` | `client_ip`, `request_path`, `request_method`, `status_code`, `user_agent`, `authenticated`, `wp_user` |
| WordPress activity (Simple History) | `_exists_:wp_event_type` | `wp_event_type`, `wp_user`, `source_ip` |

**Watch out:** the IP address is `client_ip` in one log type and `source_ip` in the other. Using the wrong one returns nothing, and "nothing" can look like "no attack."

---

## Lesson 1: Search syntax basics

```
log_type:http_request AND source:site-a.example AND status_code:(401 OR 403)
```

- Write `AND`, `OR` and `NOT` in capitals.
- Always type the operator. A space between terms means OR, which quietly widens your search.
- Use parentheses to group values: `status_code:(401 OR 403)`.
- Name the field when you exclude something: `AND NOT user_agent:MyTestTool*`. A bare `NOT MyTestTool*` leaves Graylog to guess where to look.
- Check the time range first. It's the most common cause of a false "0 results."

### The AND trap

```
source:site-a.example AND source:site-b.example     → 0 results
source:(site-a.example OR site-b.example)           → both sites
```

Graylog checks **one message at a time**, and each message has only one `source`. `AND` asks for a request sent to both sites at once, which can't exist.

- **Different fields:** usually `AND`
- **Same field, several values:** usually `OR`

![OR query across both sites returning 20,647 results](images/01-or-query-both-sites.png)
*Using `OR` for the two sites returns results from both. The same query with `AND` returned 0.*

### Exclude your own test traffic

If you run authorized attack simulations, give them a unique user agent so you can filter them out:

```
log_type:http_request AND status_code:404 AND NOT user_agent:MyTestTool*
```

---

## Lesson 2: Use top values, not the first rows

The message list is sorted by **time**. The top values table is sorted by **importance**.

In the field list, click a field such as `client_ip`, then **Show top values**. Choose your suspect from that table, not from the first rows on the page. The first rows are just the oldest or newest events.

---

## Lesson 3: Don't let the filter decide the answer

**Mistake:**
```
log_type:http_request AND client_ip:203.0.113.45 AND status_code:404
```
Then showing top values for `status_code` gives "100% 404." That tells you nothing, because the query only allowed 404s.

**Fix:** once you have a suspect, remove the status filter and look at everything it did:
```
log_type:http_request AND client_ip:203.0.113.45
```

Before you trust a "100%" or a "0," ask: **did my own query cause this?**

---

## Hunt 1: The slow scanner

**Question:** who is requesting pages that don't exist?

```
log_type:http_request AND status_code:404 AND NOT user_agent:MyTestTool*
```

Top `client_ip` showed `203.0.113.45` requesting:

```
/backup  /demo  /www  /test  /Test  /TEST  /2018  /old-site
```

**Signs of a tool, not a person:**
- The same word in several capitalizations
- Generic folder guesses
- A user agent claiming a browser version several years old
- Only about 25 requests over 8 hours: slow enough to stay under volume-based alerts

**Did it find anything?** After removing the 404 filter:

| Status | Count | Meaning |
|---|---|---|
| 404 | 25 | Guessed wrong |
| 301 | 3 | Redirected, such as `/SHOP` to `/SHOP/` |
| 200 | 3 | `/shop/` in three capitalizations: one public page |

![Top values for status_code and request_path for the scanner IP](images/02-scanner-status-codes.png)
*Top values for the scanner's IP after removing the 404 filter: case variations of the same guessed folders.*

> **Verdict:** Automated scanner looking for old or backup folders; it reached only a public page.
> **Evidence:** Repeated case variations, an outdated user agent, and the only 200s were the shop page.
> **Confidence:** High that it's a scanner; medium that it found nothing else.

**Why medium?** Its first request matched the oldest log still stored. **When activity starts right where your logs begin, you may be seeing the middle of the story.** Check your retention before calling anything "the full picture."

---

## Hunt 2: The logged-in admin with many 403s

**Question:** why did 403s spike in one week?

```
log_type:http_request AND status_code:403 AND NOT user_agent:MyTestTool*
```

Top `client_ip` pointed to `198.51.100.20`. Its top values:

| Field | Result |
|---|---|
| `authenticated` | about 54% true, 46% false |
| `wp_user` | `admin_user2` or empty |
| Paths | Hosting-dashboard and store API pages |

### A login proves the account, not the person

My first verdict was "legitimate admin, high confidence, because it's authenticated and mostly 200s." That's wrong reasoning:

| Evidence | Does it prove the user is legitimate? |
|---|---|
| Mostly authenticated | No. It proves someone logged in **as** that account. |
| Mostly 200s | No. A stolen admin account gets 200s too. |
| The name looks real | No. Attackers pick normal names too. |

Ask yourself: **what would this look like if the password were stolen?** If the answer is "the same," you need evidence from outside the logs, such as asking the account owner.

### Correlation: put two charts side by side

Logins for the account:
```
wp_event_type:user_logged_in AND wp_user:admin_user2
```

| 403 bursts | Next login |
|---|---|
| Began 12:31:25 | 12:31:37 |
| Around 14:10 | 14:13 |
| Largest, around 14:50 | 14:59 |

Neither chart explains itself, but together they suggest a session that kept expiring while the dashboard kept refreshing.

![403 refusals for one IP over an afternoon](images/03-admin-403-timeline.png)
*403 bursts for the account's IP during one afternoon.*

![Login events for the same account](images/04-admin-logins.png)
*Login events for the same account. Each burst of 403s is followed by a new login.*

**Still open:** three logins within 53 seconds. That could be login trouble, several browsers, or more than one person.

### What did the account change?

This is the most important question about a suspicious admin:
```
_exists_:wp_event_type AND source_ip:198.51.100.20
```
Show top values for `wp_event_type`. Look for `user_created`, `plugin_installed`, `plugin_activated`, password resets or deletions.

> **Verdict:** Probably the real admin having session problems.
> **Evidence:** The 403s line up with re-logins; the paths are normal dashboard pages.
> **Confidence:** Low to medium until the owner confirms and the changes search comes back clean.

---

## Writing a verdict

Every hunt ends with a conclusion, not a screenshot:

> **Verdict:** This is probably ______.
> **Evidence:** I know because ______.
> **Confidence:** low / medium / high, because ______.

A wrong verdict with a stated reason teaches more than a correct guess.

---

## Quick reference

| Goal | Query |
|---|---|
| All web requests | `log_type:http_request` |
| Two sites at once | `source:(site-a.example OR site-b.example)` |
| Exclude test traffic | `AND NOT user_agent:MyTestTool*` |
| Everything one IP did | `log_type:http_request AND client_ip:203.0.113.45` |
| Logged-out refusals | `status_code:403 AND authenticated:false` |
| An account's logins | `wp_event_type:user_logged_in AND wp_user:admin_user2` |
| What an IP changed | `_exists_:wp_event_type AND source_ip:198.51.100.20` |
| Exact path | `request_path:"/wp-json/wp/v2/users"` |

## Key lessons

1. Name the field in every condition.
2. Same field, several values: `OR`. Different fields: `AND`.
3. Choose suspects from top values, not from the first rows.
4. Before trusting a "100%" or a "0," check whether your filter caused it.
5. Once you have a suspect, remove filters and look at everything it did.
6. A login proves the account, not the person.
7. Activity that starts where your logs start may have begun earlier.
8. End every hunt with a verdict, evidence and confidence.
