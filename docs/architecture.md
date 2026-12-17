# Architecture

netvet has two parts that run on separate machines. A problem in one part does not stop the other part.

| Part | Task |
| --- | --- |
| Observer | Runs all the time. It watches BGP routes and tests the TLS key exchange of the top websites. It needs no public access. |
| Public server (`netvet.sh`) | Answers lookups from people and AI agents. It stores the events of the observer and serves the pages, the feed and the posts. |

```mermaid
flowchart TB
    subgraph obs[Observer]
        ris[RIPE RIS Live stream] --> det[BGP detector]
        tranco[Tranco list] --> pqt[Post-quantum test]
        det --> outbox[(Local event store)]
        pqt --> outbox
    end
    subgraph srv[Public server]
        proxy[HTTPS proxy]
        app[netvet API]
        events[(Event store)]
        cache[(Cache)]
        proxy --> app
        app --> events
        app --> cache
    end
    outbox -- "push over HTTPS with a token" --> proxy
    client[Browser, script or AI agent] --> proxy
```

## Rules of the design

- **Only the observer opens connections.** It pushes its events to the server. The observer needs no open port.
- **The local event store is an outbox.** Changes wait there until a push works. Each event has an ID from the observer, so the server stores no duplicates.
- **A cache can be deleted at any time.** It holds web checks, WHOIS answers and Certificate Transparency results.
- **The server writes no access log** and does not store the IP addresses of visitors. See the [privacy notice](https://netvet.sh/privacy).

## When the observer is down

The observer misses BGP events while it is down. The pages of an incident show such times as "interrupted".
After a restart, the observer learns no old routes again: the BGP stream sends only changes.
