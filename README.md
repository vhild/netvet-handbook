# netvet handbook

[netvet](https://netvet.sh) examines activity on the internet. It answers lookups for domains, hosts and IP addresses, and it watches important parts of the internet on its own.
This repository explains how netvet works. It also collects issues and feedback.

## Overview

```mermaid
flowchart LR
    subgraph users[Users]
        agent[AI agents]
        person[People]
    end
    subgraph server[Public server: netvet.sh]
        api[Lookup API, MCP server and web pages]
        store[(Event store)]
        review[Review of draft posts]
    end
    subgraph observer[Observer]
        bgp[BGP observer]
        pq[Post-quantum observer]
    end
    sources[Public sources: DNS, RDAP, RIPE RIS, RPKI, CT logs]
    news[RSS feed and news posts]

    agent --> api
    person --> api
    api --> sources
    bgp -- events --> store
    pq -- test results --> store
    store --> api
    store --> review
    review -- approved posts --> news
```

## Pages

| Page | Content |
| --- | --- |
| [Architecture](docs/architecture.md) | The parts of netvet and how they work together. |
| [Lookup](docs/lookup.md) | What happens when you look up a domain or an IP address. |
| [BGP observer](docs/bgp-observer.md) | How netvet finds suspicious and unusual BGP routes. |
| [Domain history](docs/domain-history.md) | How netvet records the changes of the top 100,000 domains. |
| [Post-quantum observer](docs/pq-observer.md) | How netvet measures post-quantum key exchange on the top websites. |
| [Posts](docs/posts.md) | From a draft to a published post. |
| [Own connection](docs/own-connection.md) | What netvet.me shows about your connection. |
| [Data sources](docs/data-sources.md) | All sources and what netvet uses them for. |
| [For AI agents](docs/for-agents.md) | API, OpenAPI, MCP server and the rules. |

## Claude Code plugin

Install the netvet plugin in Claude Code. It contains the netvet skill and the MCP server.

```text
/plugin install netvet --marketplace vhild/netvet-handbook
```

With an older Claude Code, run `/plugin marketplace add vhild/netvet-handbook`, then `/plugin install netvet@netvet`. See [plugins/netvet](plugins/netvet/README.md).

## Feedback and issues

- **Wrong result or a bug:** open an [issue](../../issues/new/choose).
- **Idea for a feature:** open an [issue](../../issues/new/choose) with the form "Idea".
- **A report of netvet is wrong, or a page violates a right:** write to contact@netvet.sh. netvet withdraws a wrong report and shows the reason on the page of the report.
- **Security problem:** see [SECURITY.md](SECURITY.md). Do not open a public issue.

## Sponsor

netvet is free and needs no account. If netvet is useful for you, you can sponsor it with the "Sponsor" button of this repository.

## Links

- Website: https://netvet.sh
- API documentation: https://netvet.sh/api
- OpenAPI: https://netvet.sh/openapi.json
- For language models: https://netvet.sh/llms.txt
- Post-quantum report: https://netvet.sh/pq
- RSS feed: https://netvet.sh/feed.xml
- Check of the own connection: https://netvet.me
