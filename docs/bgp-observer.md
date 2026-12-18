# BGP observer

BGP is the routing system of the internet. Networks (autonomous systems, AS) announce which IP ranges (prefixes) they can reach.
netvet watches the routes of well-known networks and looks for two abnormal events:

| Event | API `kind` | Meaning |
| --- | --- | --- |
| Suspicious route | `unexpected_origin` | A network announces a prefix of another network, or a part of it. It did not announce it in the 14 days before. |
| Unusual route | `unexpected_path` | A network passes routes from one provider or peer on to another provider or peer. Usually, networks do not do this. Traffic can then take another path. |

netvet sees only routes. It cannot see the cause. The cause can be a configuration error, a planned change, an agreement between the networks that netvet does not know, or an attack.
So the posts and the pages say what netvet observed, not what a network did.

netvet looks for abnormal events, not for outages.

## From a BGP update to a post

```mermaid
flowchart TD
    ris[RIPE RIS Live: BGP updates from many route collectors] --> watch{Prefix of a watched network?}
    watch -- no --> drop[Ignore]
    watch -- yes --> check{Abnormal?}
    check -- "new origin AS, not stable in the last 14 days" --> cand[Candidate]
    check -- "new unusual path" --> cand
    check -- "known and normal" --> drop
    cand --> confirm{"Seen by at least 5 peers at 2 route collectors for 5 minutes?"}
    confirm -- no --> gone[The candidate ends]
    confirm -- yes --> incident[Confirmed incident]
    incident --> draft[Draft post]
    draft --> review[Review by a person]
    review --> page["Incident page netvet.sh/i/number"]
```

## Baseline

- **Suspicious routes:** an origin is stable when it announced the prefix for at least 90 % of the last 14 days. A stable origin is normal.
- **Unusual routes:** in a learning phase, netvet records the normal patterns of each network. Later only new patterns create candidates.
- **RPKI:** RPKI data says which AS may announce a prefix. The text names an invalid route.

## Reserved AS numbers

Some AS numbers are reserved, for example for documentation or for private use. No network may use them on the internet.
They still appear in paths after configuration errors.

- A path with a reserved AS number gets no check for unusual routes.
- A route with a reserved origin AS is not a suspicious route.
- So no incident and no post names a reserved AS number as the source.

The list follows the IANA registry "Special-Purpose AS Numbers": 0, 23456, 64496 to 131071 and 4200000000 to 4294967295.

## End of an incident

An incident ends when no peer sees the route for 10 minutes.

## Limits

- netvet sees only routes that the peers of RIPE RIS receive. Many networks filter very specific routes, for example a /32.
- The stream sends only changes. After a restart, netvet does not know routes that started before.
- netvet misses an unusual route in a path that also has a reserved AS number.
