# Lookup

A lookup collects public facts about a domain, a host or an IP address.
Try it on [netvet.sh](https://netvet.sh) or with `curl https://netvet.sh/v1/lookup?q=example.com`.

## Input

```mermaid
flowchart LR
    input[Input] --> kind{Kind}
    kind -- "IP address" --> ip[IP lookup]
    kind -- "domain, for example example.com" --> domain[Domain lookup]
    kind -- "host, for example www.example.com" --> host[Host lookup and domain lookup]
    kind -- URL --> host
```

## Registered domain

netvet finds the registered domain with the ICANN part of the Public Suffix List. For example, the registered domain of `www.example.co.uk` is `example.co.uk`.

netvet does not use the private part of the list. That part names domains of companies that give subdomains to their customers, for example `github.io` or `cloudfront.net`. So `github.io` gets a normal domain lookup, and `user.github.io` gets a host lookup below `github.io`.

## Groups of a domain lookup

All groups run at the same time. If one source fails, only its group has an error. The other groups keep their facts.

| Group | Source |
| --- | --- |
| DNS records, mail security (SPF, DMARC, DKIM, MTA-STS), DNSSEC | DNS |
| Registration and age | RDAP, or WHOIS if a top-level domain has no RDAP |
| Servers: network (AS), RPKI status, provider | Routing data of RIPE RIS, RPKI data |
| BGP incidents | The netvet event store |
| Post-quantum key exchange | The netvet observer, or a live test |
| History | The [domain history](domain-history.md), only for domains of the top 100,000 |

## Requests of the start page

The start page shows the first answer at once. Slow parts come in separate requests.

```mermaid
sequenceDiagram
    participant P as Start page
    participant S as netvet.sh
    participant Src as Sources
    P->>S: GET /v1/lookup?q=example.com
    S->>Src: DNS, RDAP, routing, RPKI, events
    S-->>P: The facts of all groups
    par Website
        P->>S: GET /v1/web/example.com
        S->>Src: One HTTPS request to the website
        S-->>P: Certificate, security headers, CMS
    and Findings
        P->>S: GET /v1/domain/example.com/findings
        S-->>P: Problems with a level
    and Subdomains
        P->>S: GET /v1/domain/example.com/subdomains
        S->>Src: Certificate Transparency logs
        S-->>P: Names from certificates
    end
```

## Subdomains from Certificate Transparency

Each public TLS certificate is in Certificate Transparency logs. The names in the certificates show subdomains.
The main source is crt.sh. It is often slow, so this search has its own rules.

```mermaid
flowchart TD
    req[Request for the subdomains] --> cached{In the cache of the last 24 hours?}
    cached -- yes --> answer[Answer at once]
    cached -- no --> stored{"Top 10,000 domain with a weekly search of at most 8 days? Not with ?live=true"}
    stored -- yes --> answerStored["Answer at once, with stored: true"]
    stored -- no --> running{Search for this domain already running?}
    running -- yes --> wait[Wait for this search]
    running -- no --> place{Free place? At most 4 searches at the same time}
    place -- no --> queue[Wait for a free place]
    place -- yes --> search[Search crt.sh: database first, then web API]
    queue --> search
    search --> store[Store a complete result for 24 hours]
    wait --> done{Result within 45 seconds?}
    store --> done
    done -- yes --> answer
    done -- no --> slow["Answer: crt.sh is slow. Try again in a minute."]
```

- The search continues after 45 seconds, for at most 100 seconds. A second try then often gets the result from the cache.
- The limits protect crt.sh and the server memory, whatever the number of users.

### Stored answers of the weekly search

The [domain history](domain-history.md) searches the top 10,000 domains once a week. netvet keeps the full answer of each search.
For these domains, the API answers at once from it, if the search is at most 8 days old.

| Field | Meaning |
| --- | --- |
| `stored` | `true` if the answer comes from the weekly search. Missing for a new search. |
| `fetched_at` | The time of the search, not of the request. |
| `note` | The date of the search and how to get a new search. |

- `current` is set again at the time of the request. A certificate can end after the search.
- `?live=true` asks for a new search, for example `GET /v1/domain/example.com/subdomains?live=true`. A result of the last 24 hours can still come from the cache.
- The MCP tool `domain_subdomains` has the optional argument `live` for the same purpose.
- Use `live` only when the age matters, for example after a new certificate. The weekly answer is enough for most questions.

## Limits

- 30 requests each minute for each client address. Answers have `RateLimit-*` headers. An answer 429 has `Retry-After`.
- Results stay in the cache for up to 25 hours. Each group names its `source` and its `fetched_at` time.
