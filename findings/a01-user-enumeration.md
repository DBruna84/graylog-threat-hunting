# Finding: WordPress REST User Enumeration (OWASP A01)

**Category:** OWASP A01 — Broken Access Control (information disclosure)
**Severity:** Medium (elevated — the exposed account is an administrator)
**Status:** Confirmed → remediation identified → pending re-test
**Context:** Found during an authorized purple-team exercise on a site the author owns. All domains, IPs, and account names below are documentation values (RFC 5737 ranges) or invented.

---

## Summary

An anonymous (unauthenticated) request to the WordPress REST user-listing endpoint returned **HTTP 200** with a JSON array of user accounts — including an administrator's username (`admin_user`). No login was required. This is **username enumeration**: it hands an attacker valid usernames, which are the first ingredient of a brute-force or credential-stuffing attack.

## How it was found (the loop)

1. **Probe** — an automated OWASP A01 test exercised the REST user endpoint.
2. **Detect** — the request landed in Graylog; the `200` stood out among a run of `404`s.
3. **Confirm** — opening the public endpoint returned the user list (see below).
4. **Fix** — restrict the endpoint to authenticated requests; re-test should flip `200 → 401`.

## The log signature (sanitized)

```
message           GET /wp-json/wp/v2/users -> 200
status_code       200
request_path      /wp-json/wp/v2/users
request_method    GET
authenticated     false
wp_user_id        0
is_rest_request   true
client_ip         203.0.113.45
source            site-a.example
```

The tell: **`200` + `authenticated:false` + a sensitive data endpoint.** A 404 here would be harmless; a 200 means the server returned data to an anonymous caller.

## Detection query (Graylog)

Catch anonymous, successful hits to the user endpoint:
```
request_path:"/wp-json/wp/v2/users" AND status_code:200 AND authenticated:false
```
Also catch the author-archive enumeration variant:
```
request_path:"/" AND message:author
```
Turn the first into an **aggregation / alert** (count by `client_ip` over a short window) to flag enumeration sweeps automatically.

## Confirmation

The endpoint is a public URL — no credentials or server access needed to verify:
```bash
curl -s "https://site-a.example/wp-json/wp/v2/users" | head -c 400
```
A JSON array containing `"name"` / `"slug"` fields confirms the exposure. An empty array (`[]`), `401`, or `rest_cannot_access` means it is locked down.

## Impact

- Valid usernames (including the admin) are disclosed to anyone.
- Directly enables brute-force / credential-stuffing (the guesswork is removed).
- Severity rises when login lacks rate-limiting or account lockout.

## Remediation

**Option A — plugin (no file access):** a security plugin (e.g., Wordfence) setting to *"prevent username discovery via the REST API and `/?author=N` scans."*

**Option B — code (must-use plugin):**
```php
<?php
/* Plugin Name: Hardening — block user enumeration */

// Hide the REST users endpoint from anonymous callers
add_filter('rest_endpoints', function ($endpoints) {
    if (!is_user_logged_in()) {
        unset($endpoints['/wp/v2/users']);
        unset($endpoints['/wp/v2/users/(?P<id>[\d]+)']);
    }
    return $endpoints;
});

// Block the /?author=N enumeration redirect for anonymous visitors
add_action('template_redirect', function () {
    if (!is_user_logged_in() && isset($_GET['author'])) {
        wp_safe_redirect(home_url(), 301);
        exit;
    }
});
```

**Defense in depth:** because the username was publicly exposed before the fix, also enforce a strong password + 2FA on the admin account and add login rate-limiting / lockout.

## Re-test (proof the gap is closed)

Re-run the same probe. Success looks like **`200 → 401`** (or an empty array):
```bash
curl -s "https://site-a.example/wp-json/wp/v2/users" | head -c 200
```
The before/after — *exposed 200 → locked 401* — is the evidence the finding is remediated.

---
*Sanitized finding write-up from an authorized exercise on systems the author owns. No real domains, IPs, or account names are included.*
