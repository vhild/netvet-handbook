# For AI agents

netvet is made for AI agents that collect facts for a person. The API is free and needs no key and no account.

| Interface | Address |
| --- | --- |
| HTTP API | `https://netvet.sh/v1/...`, see [netvet.sh/api](https://netvet.sh/api) |
| OpenAPI 3.1 | [netvet.sh/openapi.json](https://netvet.sh/openapi.json) |
| MCP server | `https://netvet.sh/mcp` (Streamable HTTP) |
| Summary for language models | [netvet.sh/llms.txt](https://netvet.sh/llms.txt) |
| API catalog | [netvet.sh/.well-known/api-catalog](https://netvet.sh/.well-known/api-catalog) |
| Claude Code plugin | `/plugin install netvet --marketplace vhild/netvet-handbook`, see below |

## Claude Code plugin

The plugin `netvet` contains the netvet skill and the MCP server. Install it in Claude Code:

```text
/plugin marketplace add vhild/netvet-handbook
/plugin install netvet@netvet
```

Claude Code 2.1.275 or later can do it in one step: `/plugin install netvet --marketplace vhild/netvet-handbook`.
The skill tells Claude when netvet helps and how to read the results. The MCP server gives the 9 tools.
See [the plugin](../plugins/netvet/README.md).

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
- **`/v1/` is stable since 2027-01-01.** The section "Changes" below lists each change.
- Within `/v1/`, netvet only adds fields and values. A breaking change gets `/v2/`, and `/v1/` stays at least 6 months after that.
- Each request only reads public data. A sandbox is not needed.

## Check your own connection

`https://netvet.me/v1/me` shows the facts of the own address: network, RPKI and Tor exit. `summary.text` says in one sentence how websites probably treat the address, see [summary for agents](own-connection.md#summary-for-agents). `request.proxy_headers` lists headers that a proxy added, see [proxy headers](own-connection.md#proxy-headers). `tls_certificate` names the real certificate of netvet, see [certificate check](own-connection.md#certificate-check). The parameter `answer` of `/v1/me/dns` checks whether the resolver changes answers, see [DNS rewrite check](own-connection.md#dns-rewrite-check). The DNS test shows which resolver the environment of the agent uses. It needs no browser:

```sh
token=$(LC_ALL=C tr -dc a-z0-9 </dev/urandom | head -c 16)
for n in 1 2 3 4; do curl -s -m 5 "https://$token-$n.dns.netvet.me/" >/dev/null; done
curl -s "https://netvet.me/v1/me/dns?token=$token"
```

- The requests in the loop fail. This is expected: the names do not exist, and netvet only notes which resolver asked for them.
- Ask for the result within 2 minutes. The results are described in [own connection](own-connection.md#dns).
- The result compares the resolvers with the address of the last request. For an agent with a shell, this is the address of its environment.
- There is no MCP tool for the test. An MCP tool runs on the netvet server, so it cannot look up names with the resolver of the agent.

## Changes

The changes of `/v1/`, newest first. Until 2027-01-01, `/v1/` was in beta, and netvet renamed or removed some fields.

| Date | Change |
| --- | --- |
| 2027-01-01 | `/v1/` is stable. From now on, netvet only adds fields and values within `/v1/`. The OpenAPI version is `1` (before: `1-beta`). |
| 2026-12-31 | Fixed: each error of `/v1/` is JSON with the field `error`. Before, a missing or wrong query parameter, invalid UTF-8 in the path and a wrong method gave plain text. `/v1/incident/{number}` with a number that is not valid now gives 400 (before: 404). OpenAPI now describes `gaps` in an incident, `tls.issuer_organization` and `tls.error` in the web check, `sources[].error` in the subdomains, `docs` in an error, and both answer forms of `/v1/lookup`. |
| 2026-12-27 | New: the object `all_domains` in `/v1/pq`: the last result of each domain of the top 100,000, tested each week. See [post-quantum observer](pq-observer.md). |
| 2026-12-22 | New: the parameter `answer` and the field `rewrite` in `https://netvet.me/v1/me/dns`. See [DNS rewrite check](own-connection.md#dns-rewrite-check). |
| 2026-12-22 | New: the object `tls_certificate` in `https://netvet.me/v1/me`. See [certificate check](own-connection.md#certificate-check). |
| 2026-12-22 | New: the list `request.proxy_headers` in `https://netvet.me/v1/me`. The list `request.headers` now shows `Via`, `Forwarded` and the `X-Forwarded-` headers with the values of the client. See [proxy headers](own-connection.md#proxy-headers). |
| 2026-12-22 | New: the object `summary` (`kind`, `text`) in `https://netvet.me/v1/me`. See [summary for agents](own-connection.md#summary-for-agents). |
| 2026-12-22 | New: the DNS test for agents in `/llms.txt`, see [check your own connection](#check-your-own-connection). The API did not change. |
| 2026-12-19 | New: the fields `network.country` and `ipv6_interface` in `https://netvet.me/v1/me`. See [own connection](own-connection.md). |
| 2026-12-18 | New: `/v1/domain/{name}/subdomains` answers the top 10,000 domains at once from netvet's weekly search, with `stored` and `note`. `?live=true` and the MCP argument `live` ask for a new search. See [lookup](lookup.md#stored-answers-of-the-weekly-search). |
| 2026-12-18 | New: the field `mixed` in `/v1/pq/domain/{name}`: the last confirmation test found addresses with and without ML-KEM. See [post-quantum observer](pq-observer.md#confirmation-test). |
| 2026-12-18 | New: `/v1/domain/{name}/history` and the MCP tool `domain_history`. See [domain history](domain-history.md). |
| 2026-12-18 | Renamed: an incident has `kind` `unexpected_origin` or `unexpected_path` (before: `hijack`, `leak`), `source` (before: `actor`), and `received_from`, `passed_to`, `relationship_inferred` (before: `leak_from`, `leak_to`, `leak_inferred`). The finding `servers.incident_actor` is now `servers.incident_source`. |
| 2026-12-18 | Domains on the private part of the Public Suffix List, for example `github.io`, are now normal registered domains. |
