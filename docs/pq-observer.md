# Post-quantum observer

Servers start to use post-quantum key exchange in TLS, for example `X25519MLKEM768`.
It protects today's traffic against a later attack with a quantum computer ("harvest now, decrypt later").
netvet tests which of the top websites use it. See the [report](https://netvet.sh/pq).

## Test of a host

netvet makes one TLS 1.3 handshake on port 443 and closes the connection. It sends no HTTP request.
It offers the same groups as current browsers and reads the group that the server chose.

| Result | Meaning |
| --- | --- |
| Post-quantum | The server chose a group with ML-KEM. |
| Classic | The server chose a group without ML-KEM, for example `X25519`. |
| No website | DNS has no address for the domain and for `www.` |
| No answer | Timeout, closed port or TLS error |

The share on the report counts only the websites that answered.

## Schedule

```mermaid
flowchart LR
    list[Tranco list of the top domains] --> top[Top 10,000: each day]
    list --> ext[Ranks 10,001 to 100,000: once a week, one seventh each day]
    top --> result[(Results and history)]
    ext --> result
```

## From a change to a post

```mermaid
stateDiagram-v2
    [*] --> Classic
    Classic --> SwitchCandidate: a test gives post-quantum
    SwitchCandidate --> PostQuantum: a second test 1 hour later confirms it
    SwitchCandidate --> Classic: the second test gives classic
    PostQuantum --> FallbackCandidate: a test gives classic
    FallbackCandidate --> Classic: a second test confirms it
    FallbackCandidate --> PostQuantum: the second test gives post-quantum
```

- Large sites often change a part of their servers first. The second test shows if the change stays.
- A confirmed switch or fallback of a top 10,000 domain gives a draft post. A person reviews it, see [posts](posts.md).
- Domains of ranks 10,001 to 100,000 give no posts. Their results are on the report and in the API.
