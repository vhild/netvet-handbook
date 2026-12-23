---
name: netvet
description: Look up facts about a domain, host, URL or IP address with netvet (netvet.sh). Returns DNS records, mail security (SPF, DMARC, DKIM, MTA-STS), DNSSEC, domain registration and age, servers with network owner (AS), RPKI status, hosting or CDN provider, BGP incidents (suspicious and unusual routes), subdomains from Certificate Transparency, and website facts (TLS certificate, security headers, CMS). Use it when the user asks who runs a domain or network, if a domain or link is trustworthy or suspicious, where a site is hosted, how a domain's mail or DNS is set up, or if a network had a routing incident.
---

# netvet

netvet is an online service. It collects public facts about domains and IP addresses.
The facts come from DNS, the domain and IP registries (RDAP, WHOIS), the routes of RIPE RIS, RPKI data, Certificate Transparency logs and the netvet BGP observer.

## Base URL

Use the environment variable `NETVET_URL` if it exists. Otherwise use `https://netvet.sh`.

```sh
NETVET="${NETVET_URL:-https://netvet.sh}"
```

## Requests

All requests use `GET` and return JSON.

| Question | Request |
| --- | --- |
| Any input: domain, host, URL or IP address | `curl -s -m 30 -G "$NETVET/v1/lookup" --data-urlencode "q=<input>"` |
| A domain or a host | `curl -s -m 30 "$NETVET/v1/domain/<name>"` |
| An IP address (IPv4 or IPv6) | `curl -s -m 30 "$NETVET/v1/ip/<address>"` |
| Problems of a domain or host (findings list) | `curl -s -m 30 "$NETVET/v1/domain/<name>/findings"` |
| Subdomains from Certificate Transparency | `curl -s -m 60 "$NETVET/v1/domain/<name>/subdomains"` |
| The website of a domain or host | `curl -s -m 30 "$NETVET/v1/web/<host>"` |
| What changed at a popular domain, and when | `curl -s -m 30 "$NETVET/v1/domain/<name>/history"` |

Choose the request:

1. Start with `/v1/lookup`. It accepts a URL too and finds the host in it.
2. For a domain or host, also ask for `/findings` when the user asks if it is trustworthy, secure or well configured. It lists the problems with a severity.
3. Ask for `/subdomains` only when the user wants the subdomains or the attack surface. It is slow (5 to 40 seconds).
4. Ask for `/history` when the user asks about the past of a domain, for example a move to another provider or a new registrar. netvet records only the top 100,000 domains: for other domains `recorded` is `false`.
5. Ask for `/v1/web/` only when the website itself matters, for example for a suspicious link. It is the only request that connects to the target site.

## Results

- A domain lookup has the type `domain`. A name below the registered domain (for example `api.example.com`) gets a shorter lookup with the type `host`. The field `registered_domain` names the domain with the full facts.
- Each group of facts has a `source`. If the source failed, the group contains only `error`.
- `servers` contains a full IP lookup for each address of the domain, at most 8. `servers_not_checked` counts the others.
- An error of the whole request is `{"error": "<text>"}` with an HTTP status: 400 (bad input), 429 (rate limit), 502 (a source failed), 504 (timeout).
- Times use ISO 8601 in UTC.

Before you judge a result, read [references/reading-results.md](references/reading-results.md). It explains the fields and the signals.

## MCP tools

If the netvet MCP server (`https://netvet.sh/mcp`) is connected, you can use its tools instead of `curl`. They return the same JSON:
`lookup`, `lookup_domain`, `lookup_ip`, `domain_findings`, `domain_subdomains`, `domain_history`, `check_website`, `pq_domain` and `get_incident`.
The choice of the request and the rules below stay the same.

## Rules

- Report the facts and name the source, for example "RDAP says the domain is 12 days old".
- Do not add facts that the result does not contain.
- A group with `error` means "unknown". Do not report it as "missing" or "bad".
- netvet gives signals, not a verdict. Combine several signals before you call a domain suspicious. Say how sure you are.
- netvet never returns contact data of domain owners. Do not try to find such data with netvet.
- The rate limit is 30 lookups per minute for each client. On a 429 answer, wait one minute. Do not use netvet for mass scans.
- If the server does not answer, tell the user. Do not guess the facts.
- Keep the answer short. Show the important facts first. Offer more details.
