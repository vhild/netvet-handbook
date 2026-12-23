# Reading netvet results

This file explains the fields of a netvet result and the signals in them.
A signal alone proves nothing. Combine signals and name the facts.

## IP lookup (`/v1/ip/<address>`, and each entry of `servers`)

| Field | Meaning |
| --- | --- |
| `address.special_purpose` | The address is private, loopback, documentation or similar. netvet does no other lookups for it. |
| `reverse_dns.names` | The PTR names of the address. |
| `reverse_dns.confirmed` | `true` if the first PTR name resolves back to the address. |
| `routing.routed` | `false` if no route in the global routing table covers the address. |
| `routing.prefix` | The announced prefix that contains the address. |
| `routing.origins` | The networks (AS number and name) that announce the prefix. |
| `routing.ris_peers_seeing` | How many RIPE RIS peers see the prefix. |
| `routing.typical_ris_peers` | The median for all prefixes. A much lower `ris_peers_seeing` means a small visibility. A higher value is normal. |
| `routing.data_from` | The time of the routes. They can be some hours old, so a very new route can be missing. |
| `rpki.routes[].status` | `valid`, `invalid` or `not-found` for each route (prefix and origin). |
| `registration` | The owner of the IP range from RDAP: name, range, owner, country, abuse email. `owner` is `null` if the registry names no organization, for example if the owner is a person. This is not a bad signal. |
| `network_type` | A known CDN, cloud or hosting provider, for example `{"provider": "Hetzner", "kind": "hosting"}`. Missing means "not in the built-in list", not "not a provider". |
| `netvet_events.incidents` | BGP incidents of the last 30 days. `kind` is `unexpected_origin` or `unexpected_path`. `role` is `source` (this network announced or passed on the routes) or `affected` (its prefix was involved). netvet does not know the cause. |

### Signals

| Fact | Meaning |
| --- | --- |
| RPKI `invalid` | The origin network has no permission from the owner for this prefix, or a wrong prefix length. This can be a configuration error or an unauthorized announcement. |
| RPKI `not-found` | The owner published no ROA. This is common and not a problem by itself. |
| Several `origins` | More than one network announces the prefix. This is normal for anycast, but can be an unauthorized announcement. Check `netvet_events`. |
| `routing.routed` is `false` | The address is not reachable on the internet now. |
| An incident with role `source` | netvet saw a suspicious or unusual route from this network recently. The cause can be an error. |
| `network_type.kind` is `hosting` or `cloud` | Anybody can rent a server there. The provider does not say who runs the service. |
| `reverse_dns.confirmed` is `false` | The PTR name does not match. This is common and weak as a signal. For a mail server it can cause delivery problems. |

## Domain lookup (`/v1/domain/<name>`)

| Field | Meaning |
| --- | --- |
| `registered_domain` | The domain that a registry registered, for example `example.co.uk`. |
| `dns.exists` | `false` if the name does not exist (NXDOMAIN). |
| `dns.cname_chain` | The CNAME records from the name to the final name. |
| `dns.a`, `dns.aaaa`, `dns.ns`, `dns.mx`, `dns.txt`, `dns.caa`, `dns.https` | The DNS records. |
| `dns.problems` | Record types that netvet could not look up. |
| `mail_security.spf`, `dmarc`, `dmarc_policy` | The SPF record, the DMARC record and its policy (`none`, `quarantine`, `reject`). |
| `mail_security.mta_sts`, `tls_rpt`, `bimi`, `dkim_selectors` | More mail security records. netvet tests only common DKIM selector names. Other selectors can exist. |
| `dnssec.signed` | `true` if the parent zone has a DS record for the registered domain. |
| `registration` | Registrar, `created`, `expires`, `last_changed`, `age_days` and `status` values, from RDAP or WHOIS. |
| `providers` | Outside services that the DNS records show, with the record as `evidence`. Examples: Microsoft 365, Google Workspace, Cloudflare. |
| `services.records` | SRV records of common services. The target `.` means "the domain does not offer the service". |
| `common_subdomains` | Which of about 40 usual names exist. If `wildcard` is `true`, the zone answers every name, and the list means little. |
| `servers` | An IP lookup for each address. See above. |

### Signals

| Fact | Meaning |
| --- | --- |
| `age_days` below 30 | A new domain. Most phishing domains are new. Many good domains are new too. |
| `expires` soon | The owner can lose the domain. For a known brand this is a risk. |
| Status `clientHold`, `serverHold` | The domain does not resolve. A registry or registrar stopped it, often because of abuse or a missing payment. |
| Status `pendingDelete`, `redemptionPeriod` | The domain is about to expire. |
| No `clientTransferProhibited` | No transfer lock. A stolen registrar account can move the domain more easily. |
| No SPF, or no DMARC, or DMARC policy `none` | Others can send mail in the name of the domain more easily. |
| SPF ends with `+all` | Every server may send mail for the domain. This is a serious mistake. |
| `dnssec.signed` is `false` | Common. It is a weak signal. |
| No CAA record | Every certificate authority may issue certificates. Common. |
| `dns.exists` is `false` | The name does not exist. A link to it does not work. |
| Name servers or servers in one AS only | The domain depends on one network. An outage of that network stops the domain. |
| A name that looks like a known brand, but with a different registrar, young age and cheap hosting | A typical lookalike or phishing pattern. Compare with a lookup of the real brand domain. |

## Findings list (`/v1/domain/<name>/findings`)

| Field | Meaning |
| --- | --- |
| `findings[]` | The problems, sorted by severity. Each has a stable `id`, a `severity`, a `group`, a `text` and the `evidence`. |
| `severity` | `high`: a serious problem or a strong warning sign. `medium`: a real weakness. `low`: a missing good practice. |
| `counts` | The number of findings of each severity. |
| `not_checked[]` | Groups whose source failed. Their rules did not run. |

### Signals

- Report the `high` and `medium` findings first. Mention `low` findings only briefly. They are common, also for large companies.
- No findings does not mean "safe". Check `not_checked`, and remember that the rules do not judge the website or the purpose of the domain.
- `dns.dangling_cname_claimable` is a serious risk: another person can probably take over the subdomain. `dns.dangling_cname` is often an old record that the owner forgot. Name the subdomains from the evidence.
- `dns.dangling_ns_claimable` and `mail.dangling_mx_claimable` are even more serious: another person could answer the DNS requests of the zone, or receive its mail. `dns.dangling_ns` and `mail.dangling_mx` are broken records without that risk.
- `dns.ns_mismatch` means that the parent zone (for example `.com`) lists other name servers than the zone itself. It is often an old entry. A dangling NS finding with "only in the parent zone" in its evidence is the dangerous case.
- `web.unclaimed_github_pages` means: a name points to GitHub Pages, but GitHub shows its page for an unclaimed site. Another person can probably publish a site under this name. netvet cannot see if the owner verified the domain at GitHub, which prevents this. It comes from a connection to the site.
- `web.tls_invalid` means: browsers show a warning for the website. The evidence has the reason, for example `Expired`, `NotValidForName` (the certificate is for another name) or `UnknownIssuer` (self-signed or an untrusted issuer). It is often a configuration error, not an attack. Phishing sites usually have a valid certificate, so a valid certificate is no sign of trust.
- `web.tls_expires_soon` means: the certificate is valid, but it ends in 7 days or less. Automatic renewal usually happens much earlier, so the renewal probably failed. Visitors see a warning after the end date.
- `web.no_https` means: the final page of the website does not use HTTPS. Others on the network can read and change the page and what a visitor sends. Tell the user not to enter passwords or payment data there.
- A group `web` in `not_checked` means that netvet could not load the website. The website rules did not run.
- `dns.not_found` together with a failed registration lookup ("does not know") means that the domain is very likely not registered.
- A finding is a fact with a rule. Quote its `evidence` when you explain it.

## Subdomains (`/v1/domain/<name>/subdomains`)

| Field | Meaning |
| --- | --- |
| `names[]` | Names from certificates. `current` is `true` if a valid certificate exists now. `last_expiry` is the last expiry date. |
| `wildcards` | Wildcard names, for example `*.example.com`. |
| `sources[]` | The CT sources and their status. One source can fail. Then the list can be incomplete. |
| `truncated` | `true` if netvet left out names. `total` is the number before the limit. |

### Signals

- Names like `vpn`, `remote`, `citrix`, `owa`, `jenkins` or `gitlab` show services that face the internet.
- Many certificates for a new domain can show a phishing kit.
- A name in the list does not mean that the name exists in DNS now. Do a host lookup for it.

## Web check (`/v1/web/<host>`)

| Field | Meaning |
| --- | --- |
| `status` | `ok`, `blocked` (the site owner opted out with robots.txt), `refused` (not a public address), `unreachable` (no answer). `message` has the reason. |
| `checked_host` | The host that netvet checked. It is `www.<host>` if the host itself has no website. |
| `http` | Final status code, final URL, the redirects, and `https` for the final page. |
| `tls` | Certificate: `valid`, `error`, issuer, subject, validity dates, names. |
| `server` | The `Server` and `X-Powered-By` headers. |
| `technologies` | CMS or framework with the evidence, for example WordPress. |
| `security_headers` | HSTS, CSP and others. `value` is `null` if the header is missing. |
| `security_txt` | The security contact of the site (RFC 9116). |
| `unclaimed` | Only if the page is the error page of a hosting service for an unclaimed name. Today only GitHub Pages. |
| `from_cache` | `true` if the result is up to 12 hours old. |

### Signals

| Fact | Meaning |
| --- | --- |
| `tls.valid` is `false` | The certificate is expired, self-signed or for another name. Browsers show a warning. |
| Redirects to another registered domain | The link leads somewhere else. Name the final domain. |
| `http.https` is `false` | The final page uses no encryption. |
| No security headers | Common on small sites. It is a weak signal. |
| `security_txt` exists | The operator cares about security reports. A positive signal. |
| Old CMS version in `technologies` | The site may have known security holes. |
| `status` is `blocked` | The site owner does not allow the check. This is not a bad signal. |
| `unclaimed` exists | The name points to the hosting service, but no customer uses it. Another person can probably take over the name. A serious risk. |
