# For AI agents

netvet is made for AI agents that collect facts for a person. The API is free and needs no key and no account.

| Interface | Address |
| --- | --- |
| HTTP API | `https://netvet.sh/v1/...`, see [netvet.sh/api](https://netvet.sh/api) |
| OpenAPI 3.1 | [netvet.sh/openapi.json](https://netvet.sh/openapi.json) |
| MCP server | `https://netvet.sh/mcp` (Streamable HTTP) |
| Summary for language models | [netvet.sh/llms.txt](https://netvet.sh/llms.txt) |
| API catalog | [netvet.sh/.well-known/api-catalog](https://netvet.sh/.well-known/api-catalog) |

## Which request to use

```mermaid
flowchart TD
    q[Question of the person] --> t{About what?}
    t -- "a domain, host, URL or IP address" --> l["/v1/lookup?q=..."]
    t -- "is it trustworthy or safe" --> f["/v1/domain/{name}/findings"]
    t -- "which subdomains exist" --> s["/v1/domain/{name}/subdomains"]
    t -- "the website itself" --> w["/v1/web/{host}"]
    t -- "what changed at a domain" --> h["/v1/domain/{name}/history"]
    t -- "post-quantum TLS" --> p["/v1/pq/domain/{name}"]
    t -- "a BGP incident" --> i["/v1/incident/{number}"]
```

## Rules

- 30 requests each minute for each client address. MCP calls count too. Read `RateLimit-Remaining`, and wait `Retry-After` seconds after an answer 429.
- **`/v1/` is in beta until 2027-01-01.** Until then, netvet can rename or remove fields. The section "Changes" below lists each change.
- From 2027-01-01, within `/v1/`, netvet only adds fields. A breaking change then gets `/v2/`, and `/v1/` stays at least 6 months after that.
- Each request only reads public data. A sandbox is not needed.

## Changes

The changes of `/v1/` during the beta, newest first.

| Date | Change |
| --- | --- |
| 2026-12-19 | New: the fields `network.country` and `ipv6_interface` in `https://netvet.me/v1/me`. See [own connection](own-connection.md). |
| 2026-12-18 | New: `/v1/domain/{name}/subdomains` answers the top 10,000 domains at once from netvet's weekly search, with `stored` and `note`. `?live=true` and the MCP argument `live` ask for a new search. See [lookup](lookup.md#stored-answers-of-the-weekly-search). |
| 2026-12-18 | New: the field `mixed` in `/v1/pq/domain/{name}`: the last confirmation test found addresses with and without ML-KEM. See [post-quantum observer](pq-observer.md#confirmation-test). |
| 2026-12-18 | New: `/v1/domain/{name}/history` and the MCP tool `domain_history`. See [domain history](domain-history.md). |
| 2026-12-18 | Renamed: an incident has `kind` `unexpected_origin` or `unexpected_path` (before: `hijack`, `leak`), `source` (before: `actor`), and `received_from`, `passed_to`, `relationship_inferred` (before: `leak_from`, `leak_to`, `leak_inferred`). The finding `servers.incident_actor` is now `servers.incident_source`. |
| 2026-12-18 | Domains on the private part of the Public Suffix List, for example `github.io`, are now normal registered domains. |
