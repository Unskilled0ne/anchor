# anchor

**Absolute links built from a trusted host, not the request's `Host` header — reset-link poisoning proven blocked both ways in CI.**

Host-header injection turns a password-reset email into a credential thief: the
app builds the reset URL from the incoming `Host` header, an attacker sends the
request with `Host: evil.example`, and the victim's email now links to the
attacker's site — handing over the token on click. `anchor` shows the link
**being poisoned**, then shows the allowlisted builder ignoring the spoof — on
every push.

```
build_link_unsafe("evil.example", "/reset", token)        ─► https://evil.example/reset?token=…  → POISONED (the risk)
build_link_safe(  "evil.example", …, allowed, canonical)  ─► https://app.corp/reset?token=…        → canonical
build_link_safe(  "app.corp.evil.example", …)             ─► https://app.corp/reset?token=…        → canonical (no suffix match)
build_link_safe(  "www.app.corp", …)                       ─► https://www.app.corp/reset?token=…    → honoured (allowlisted)
```

## How it works

[`anchor.py`](anchor.py):

- **`build_link_safe(host_header, path, token, allowed, canonical)`** — uses the
  request's host **only** if it exactly matches the allowlist, otherwise falls
  back to the configured canonical host. A spoofed, suffix-look-alike, ported,
  empty or missing header all fall back, so the token is never emitted onto an
  attacker-controlled host.
- **`build_link_unsafe`** — trusts the `Host` header, included only to
  demonstrate the poisoning in the tests.

Pinning to a known-good host — rather than sanitising a hostile one — is what
makes this robust.

## Run it

Requires Docker.

```bash
bash tests/run_hosthdr.sh
```

Expected tail:

```
 anchor host-header: 8 passed, 0 failed
```

## Layout

```
anchor.py            build_link_safe (allowlist + canonical) + build_link_unsafe (the demo)
tests/test_anchor.py the two-way proof (poisoning demonstrated, then ignored; allowlisted host honoured)
tests/run_hosthdr.sh runs it in a pinned Python image
.github/workflows/   CI: the host-header proof + shellcheck
```

## Limits (what this does and does not prove)

- **`X-Forwarded-Host` is the same trap.** Behind a proxy, the forwarded-host
  and forwarded-proto headers are attacker-controlled unless your proxy sets
  them and strips inbound copies. Treat them exactly like `Host` — allowlist or
  ignore.
- **Configure the canonical host; don't derive it from the request.** The whole
  point is a value that lives in config, not one computed from the thing you
  don't trust. Keep the allowlist small and exact (no wildcard suffixes).
- **This governs link generation, not routing.** Virtual-host routing and TLS
  SNI are separate; anchor is about what host ends up in URLs you *send*
  (emails, redirects, canonical tags).
- **Bind the token to its purpose too.** A leaked reset token is worse if it is
  long-lived or reusable — scope it, expire it, and single-use it (complementary
  to this control).

## License

MIT — see [LICENSE](LICENSE).
