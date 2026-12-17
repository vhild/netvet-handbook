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
    t -- "post-quantum TLS" --> p["/v1/pq/domain/{name}"]
    t -- "a BGP incident" --> i["/v1/incident/{number}"]
```

## Rules

- 30 requests each minute for each client address. MCP calls count too. Read `RateLimit-Remaining`, and wait `Retry-After` seconds after an answer 429.
- Within `/v1/`, netvet only adds fields. A breaking change gets `/v2/`, and `/v1/` stays at least 6 months after that.
- Each request only reads public data. A sandbox is not needed.
