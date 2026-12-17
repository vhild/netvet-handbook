# BGP observer

BGP is the routing system of the internet. Networks (autonomous systems, AS) announce which IP ranges (prefixes) they can reach.
netvet watches the routes of well-known networks and looks for two abnormal events:

| Event | Meaning |
| --- | --- |
| Hijack | A wrong network announces a prefix of another network, or a part of it. |
| Route leak | A network passes routes to neighbors that must not get them. Traffic then takes a wrong path. |

netvet looks for abnormal events, not for outages.

## From a BGP update to a post

```mermaid
flowchart TD
    ris[RIPE RIS Live: BGP updates from many route collectors] --> watch{Prefix of a watched network?}
    watch -- no --> drop[Ignore]
    watch -- yes --> check{Abnormal?}
    check -- "new origin AS, not stable in the last 14 days" --> cand[Candidate]
    check -- "new leak pattern" --> cand
    check -- "known and normal" --> drop
    cand --> confirm{"Seen by at least 5 peers at 2 route collectors for 5 minutes?"}
    confirm -- no --> gone[The candidate ends]
    confirm -- yes --> incident[Confirmed incident]
    incident --> draft[Draft post]
    draft --> review[Review by a person]
    review --> page["Incident page netvet.sh/i/number"]
```

## Baseline

- **Hijacks:** an origin is stable when it announced the prefix for at least 90 % of the last 14 days. A stable origin is normal.
- **Route leaks:** in a learning phase, netvet records the normal patterns of each network. Later only new patterns create candidates.
- **RPKI:** RPKI data says which AS may announce a prefix. An invalid route makes a hijack text stronger.

## End of an incident

An incident ends when no peer sees the route for 10 minutes.

## Limits

- netvet sees only routes that the peers of RIPE RIS receive. Many networks filter very specific routes, for example a /32.
- The stream sends only changes. After a restart, netvet does not know routes that started before.
