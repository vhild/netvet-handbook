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
The headline of the page counts the top 10,000, which netvet tests each day. A second line gives the share of all 100,000 domains, from the last test of each domain.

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
    SwitchCandidate --> PostQuantum: the confirmation test agrees
    SwitchCandidate --> Classic: the confirmation test gives classic or mixed
    PostQuantum --> FallbackCandidate: a test gives classic
    FallbackCandidate --> Classic: the confirmation test agrees
    FallbackCandidate --> PostQuantum: the confirmation test gives post-quantum or mixed
```

- Large sites often change a part of their servers first. The confirmation test about 1 hour later shows if the change stays.
- A confirmed switch or fallback of a top 10,000 domain gives a draft post. A person reviews it, see [posts](posts.md).
- Domains of ranks 10,001 to 100,000 give no posts. Their results are on the report and in the API.

## Confirmation test

The daily test makes one handshake with one address of each host. The confirmation test of a candidate is more exact:

- It tests all addresses of the host, at most 8. IPv4 first, as in the daily test.
- It tests each address 3 times, with a pause of 2 seconds between the rounds.
- A change counts only if all answers agree.

| Result of an address | Meaning |
| --- | --- |
| Post-quantum | All answers use ML-KEM. |
| Classic | No answer uses ML-KEM. |
| Unstable | Some answers use ML-KEM and some do not. Probably several servers share this address. |

A domain is **mixed** if no host uses ML-KEM on all its addresses, and some addresses use ML-KEM or are unstable.
A mixed result confirms no change. The domain keeps its known state, and nothing gets a post.

`/v1/pq/domain/{name}` then has the field `mixed`:

```json
"mixed": { "at": "2026-12-18T14:00:00Z", "pq_addresses": 0, "unstable_addresses": 1, "addresses": 1 }
```

| Field | Meaning |
| --- | --- |
| `pq_addresses` | The addresses that use ML-KEM in all answers. Can be 0. |
| `unstable_addresses` | The addresses with answers with and without ML-KEM. |
| `addresses` | The addresses that answered. |

The field appears only when the last confirmation test was mixed. A later clear confirmation test removes it.

## Unstable domains

Some domains switch back and forth within a few days, for example between two providers. So netvet treats the two directions differently:

| Change | Post |
| --- | --- |
| A switch to ML-KEM | At once, after the confirmation test. |
| A fallback to classic | Only if the fallback still holds after 3 days. |

- If the domain uses ML-KEM again within the 3 days, the fallback gets no post, and the return gets no post either.
- If the fallback got a post, the return to ML-KEM gets its own post.

## Limits

- DNS can give other addresses in other regions or at other times. netvet sees only the addresses of its own DNS answer.
- 3 handshakes do not find every unstable address. An address that gives a different answer only rarely can pass the test. A person reviews each post.
