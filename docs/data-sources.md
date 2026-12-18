# Data sources

| Source | Use |
| --- | --- |
| DNS | Records, mail security, DNSSEC. netvet runs its own resolver. |
| RDAP and WHOIS | Registration and age of a domain. |
| RIPE RIS | Routing: which network announces an address. The BGP observer uses the RIS Live stream. |
| RIPE NCC list of network names | The name and the country of a network. |
| RPKI (rpki-client) | Which network may announce a prefix. |
| CAIDA AS relationships | Which network is a customer, provider or peer of another network. For route leaks. |
| Certificate Transparency (crt.sh) | Subdomains from public certificates. |
| Tranco list | The ranking of the top domains for the post-quantum test. |
| Tor Project | The list of Tor exit addresses for the check of the [own connection](own-connection.md). |
| The website itself | Only the web check (`/v1/web/{host}`) and the post-quantum test connect to it. |

Each answer names the `source` of each group and the time `fetched_at`.
The sources can contain errors, and the data can be old or incomplete. The results are signals and not a verdict.
