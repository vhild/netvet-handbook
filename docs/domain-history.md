# Domain history

netvet records how important domains change over time. An agent can ask: "What changed at this domain, and when?"

Examples:
- When did the domain move to another hosting provider?
- Did the domain change its name servers or its registrar in the last weeks?
- Since when does the domain have DMARC with `p=reject`?

## Domains

| Part of the Tranco list | Ranks | Check |
| --- | --- | --- |
| Top list | 1 to 10,000 | Each day |
| Extended list | 10,001 to 100,000 | Once a week |

- netvet does not record the domains that users look up.
- A domain that leaves the list keeps its history. netvet does not check it any more.

## Facts

netvet stores a short, normalized form of each fact, not the whole lookup result. A fact counts only if its change means something to a person.

| Group | Facts |
| --- | --- |
| `dns` | Name servers, mail servers, CAA, DNSSEC |
| `mail` | SPF, DMARC (policy and record), MTA-STS |
| `hosting` | Networks (AS numbers), providers, IPv6, RPKI state |
| `certificate` | Certificate authority, start and end date |
| `web` | Redirect to another domain, the names of the security headers |
| `registration` | Registrar, creation and expiry date, status codes |
| `post_quantum` | The key exchange, from the [post-quantum observer](pq-observer.md) |
| `subdomains` | Names from Certificate Transparency that were added or removed. Only for the top list. |

## Change rules

```mermaid
flowchart TD
    check[Check of a fact] --> same{Same value as stored?}
    same -- yes --> keep[No change]
    same -- no --> readable{Could netvet read the fact?}
    readable -- no --> limit{Unreadable for 7 days?}
    limit -- no --> keep
    limit -- yes --> na[Change to 'not available']
    readable -- yes --> again[Check again after at least 55 minutes]
    again --> confirmed{Same new value?}
    confirmed -- yes --> change[Change with its date]
    confirmed -- no --> keep
```

- A new value must show up in two checks. So a short error does not create a change.
- A fact that netvet cannot read keeps its last value for 7 days.

## Request

```sh
curl "https://netvet.sh/v1/domain/example.com/history?since=2026-01-01&group=dns"
```

- `since`, `group` and `limit` are optional. The default limit is 100 changes, the maximum is 1000.
- A host, for example `www.example.com`, gives the history of its registered domain.
- The answer has `current`: the value of each fact and since when it holds. It also has `changes`, newest first.
- A domain outside the list gives `recorded: false`.
- The MCP tool `domain_history` gives the same answer.
