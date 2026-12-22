# Own connection (netvet.me)

[netvet.me](https://netvet.me) answers one question: what does the internet see of my connection?
Try it in a browser, or with `curl https://netvet.me/ip`.

The check covers only the connection. It does not check the computer. A browser cannot see open ports, the DNS settings or the installed software.

## Privacy

- netvet sends the address of the visitor to nobody.
- netvet does not write the address or the request facts to the disk or into a log.
- All facts come from lists that are already on the server.
- The values of "What scripts can read" stay in the browser. netvet does not receive them.
- The time zone of the browser stays in the browser.
- The STUN server of the WebRTC test sees the same address as the page. It writes no log.
- The name server of the DNS test sees the address of your DNS resolver. netvet keeps it 2 minutes in memory with a random token and writes no log. The script loads the file `/tz.json`, which is the same for each visitor.
- The link "Full lookup" opens a normal [lookup](lookup.md) of the address. That lookup asks the registry and DNS servers. So it starts only after a click.

## Facts

| Fact | Content | Source |
| --- | --- | --- |
| Address | The IP address of the request and its version. | The connection |
| Other version | The address of the other IP version, or a note that the version does not work. | A test over `v4.netvet.me` or `v6.netvet.me` |
| Network | AS number, name and prefix. | Routing table of RIPE RIS and the list of network names of RIPE NCC |
| Country of the network | The country where the network is registered. | The list of network names |
| Size of the network | The IPv4 prefixes, the IPv4 addresses and the IPv6 prefixes that the network announces. See below. | Routing table of RIPE RIS |
| Time zone of your browser | The time zone and its country. See below. | The browser |
| Route check (RPKI) | Valid, invalid or unknown. | The RPKI data of netvet |
| Type of the network | CDN, cloud or hosting provider, if netvet knows the network. | A built-in list of large networks |
| WebRTC | The addresses that a website can learn through WebRTC. See below. | A test with the STUN server of netvet |
| NAT type | Does your NAT use the same public port for each destination? See below. | The WebRTC test, with a second port of the STUN server |
| DNS | The resolvers that look up names for your device, and a possible DNS leak. See below. | A test with the name server of netvet |
| Tor exit | Yes or no. | The exit list of the Tor Project |
| Second half of the IPv6 address | Hardware, manual or random. See below. | The address |
| What scripts can read | Screen and device, settings and the graphics card. See below. | The browser |
| Your request | Kind of client, browser and system, HTTP version, TLS, key exchange, privacy signals, languages and all request headers. See below. | The request |

Rules for the text:

1. A hosting provider or a CDN is not a proof of a VPN. The page says: "Normal for a VPN, a relay service or a cloud server."
2. If no sign exists, the page does not say "no VPN". netvet knows only a few large networks.
3. The page does not judge the visitor and shows no "risk score".
4. If a list is missing or too old, the fact is "unknown".

### Country of the network

The country of the network is the country of its registration. It is not the location of the visitor.
A large provider, a VPN or a cloud network can serve visitors in many countries.
The browser gives the name of the country in the language of the visitor.

### Size of the network

netvet counts the routes of the origin AS in the routing table of RIPE RIS.

| Fact | Rule |
| --- | --- |
| IPv4 prefixes | The routes with this origin. A prefix with several origins counts for each of them. |
| IPv4 addresses | The union of the IPv4 prefixes. A prefix inside a larger prefix of the same AS does not count twice. |
| IPv6 prefixes | The routes with this origin. IPv6 has no count of addresses: the numbers are too large to mean something. |

Example: "AS3320 announces 915 IPv4 prefixes with 34.3 million addresses and 42 IPv6 prefixes."

- The table counts only routes that at least 10 RIS peers see.
- The numbers show the announced size, not the number of customers.
- netvet computes the table again with each new routing table.

### Time zone of your browser

The script reads the time zone of the browser, for example `Europe/Berlin`. The file `/tz.json` gives its country. It comes from the IANA time zone database.

| Case | Text |
| --- | --- |
| Same country as the network | Only the time zone. |
| Different country | "Your browser is set to Germany, but the network is registered in the United States. This is normal for a VPN, a relay service or travel." |
| Unknown time zone or no country of the network | Only the time zone. |

- The language of the browser is only a second sign: many people use `en-US` in all countries. A different language region alone gives no text.
- Without JavaScript, the row is missing.
- The time zone is not in `/v1/me`. Only the browser knows it.

### What scripts can read

The script of each website can read these values without a question to the visitor. The page shows them, so the visitor sees what a website learns.

| Group | Values |
| --- | --- |
| Screen and device | Screen size, window size, pixel ratio, color depth, touch points, processor cores, memory (only Chrome and Edge, at most "at least 8 GB") |
| Settings | Dark mode, reduced motion, cookies, all languages, Global Privacy Control (with the value of the header `Sec-GPC`) |
| Graphics | The name of the graphics card from WebGL. Some browsers give only a general name. Chrome-based browsers add the graphics layer ANGLE: the page shows the card only, and the full name on hover. |

- A value that the browser does not give is "Not available".
- The values stay in the browser. They are not in `/v1/me`.
- netvet computes no score of how rare a browser is. A score needs the data of other visitors, and netvet stores none.
- The section ends with a note: together, these values can recognize a browser on other websites, also without cookies (browser fingerprinting). Tor Browser, Brave and Firefox with resistFingerprinting make some values the same for all users, or random.
- Without JavaScript, the section says that websites cannot read these values.

### WebRTC

WebRTC is the part of the browser for video calls. The script of any website can use it to learn the addresses of the browser, without a question. A VPN in the browser, for example an extension, is often only a proxy. WebRTC can go around it.

The script of the page asks the STUN server of netvet (UDP ports 3478 and 3479 on `v4.netvet.me` and `v6.netvet.me`) for the address that it sees.

| Case | Text on the page |
| --- | --- |
| The same address as the page | "WebRTC shows no other address than the page." |
| Another address | "WebRTC shows 84.150.x.x of AS3320 (DTAG), DE. The page sees …. A website can see this address, also behind a VPN." |
| An IPv6 address, but the page came over IPv4 | "Your VPN possibly does not cover IPv6." |
| Local addresses | "Your browser hides your local addresses." or "WebRTC shows your local address 192.168.1.20." |
| No answer over UDP | "Your connection, your VPN or a browser setting blocks it." |
| WebRTC off | "WebRTC is off or blocked in your browser." |

- An IPv6 address in the same /64 network as the page counts as the same address. A device has several addresses there.
- For another address, the script asks `GET /v1/me/network?ip=` for its network. netvet uses only its own lists and stores nothing.
- Without JavaScript, the row is missing.

### NAT type

Most routers and providers translate addresses (NAT). The WebRTC test asks the STUN server of netvet on two ports, 3478 and 3479. If both ports see the same public port, direct connections for calls and games usually work.

| Case | Text on the page |
| --- | --- |
| Same port (endpoint-independent mapping) | "IPv4: same port for each destination. Calls and games usually connect directly." |
| Another port (symmetric NAT) | "IPv4: symmetric NAT. Calls and games often need a relay server." |
| Port 3479 gets no answer | "IPv4: unknown, port 3479 gets no answer." |

If IPv4 and IPv6 have the same result, the row shows one line: "IPv4 and IPv6: same port for each destination. Calls and games usually connect directly."

- netvet has one IPv4 address. So the test sees only the mapping of the NAT, not its filtering. The full test of RFC 5780 needs a second address.
- With a VPN, the test shows the NAT of the VPN server.
- IPv6 normally has no NAT. The lines for IPv6 say "your connection".
- Without JavaScript or without WebRTC, the row is missing.

### Key exchange

The row "Key exchange" in "Your request" names the key exchange group of the TLS connection, as Go names it.

| Group | Text on the page |
| --- | --- |
| A group with ML-KEM, for example `X25519MLKEM768` | "Post-quantum: your browser and netvet use ML-KEM." |
| A classic group, for example `X25519` or `CurveP256` | "Classic: an attacker who records the connection today can possibly decrypt it later with a quantum computer." |
| No value | "Unknown", for example for a resumed connection without a new key exchange |

- `GET /v1/me` has the fields `request.tls.key_exchange` and `request.tls.post_quantum`.
- netvet watches the same fact for large websites: see the [post-quantum observer](pq-observer.md).

### DNS

A VPN must also carry the DNS requests. Otherwise the internet provider sees the names of the websites that you visit. This is a DNS leak.

1. The script makes a random token and lets the browser look up 4 names, for example `k7f3q9x2m4p8-1.dns.netvet.me`. No cache knows these names.
2. Your resolver asks the name server of netvet for the names. The name server answers that the names do not exist. So the browser opens no connection.
3. The script asks `GET /v1/me/dns?token=` for the resolvers of the token.

| Result | Text on the page |
| --- | --- |
| `same_network` | "Normal: the same network as the page." |
| `public_resolver` | "Public DNS of Cloudflare. If you did not choose it, your browser probably uses Secure DNS." |
| `possible_leak` | "Possible leak: the page came through AS49981 (WorldStream), NL. Your internet provider possibly sees the names that you look up." |
| `other_network` | "Another network than the page. Some providers and VPNs do this." |
| `no_request` | "No DNS request arrived. An extension or a setting possibly blocks the test." |
| `unknown_network` | "netvet does not know the network of some resolvers." |

- `possible_leak` needs two signs: the page came through a hosting, cloud or CDN network or through Tor, and a resolver is in an ordinary network. A resolver in another hosting network is no leak: many VPNs run their resolvers there.
- The public resolvers are Cloudflare, Google, Quad9, OpenDNS, NextDNS and AdGuard.
- Some resolvers send a part of your address with the question (EDNS Client Subnet). The page shows it: "Your resolver tells websites a part of your address: 203.0.113.0/24."
- The test sees only the last resolver. A router that forwards the requests to the provider shows the resolver of the provider.
- Without JavaScript, the row is missing.

### DNS rewrite check

Some resolvers give an address for a name that does not exist, for example of an advertising page or a block page. Then a typing error in a name leads to another server. A client without a browser can check it after the DNS test, with the same token:

```sh
answer=$(python3 -c 'import socket, sys
try: print(",".join(sorted({a[4][0] for a in socket.getaddrinfo(sys.argv[1], None)})))
except socket.gaierror as e: print("none" if e.errno in (socket.EAI_NONAME, getattr(socket, "EAI_NODATA", 0)) else "")' "$token-5.dns.netvet.me")
curl -s "https://netvet.me/v1/me/dns?token=$token&answer=$answer"
```

| `rewrite.result` | Meaning |
| --- | --- |
| `no_rewrite` | The name has no address. This is correct. |
| `rewritten` | The resolver gave addresses. `rewrite.addresses` names their networks. |

- `answer` is `none` or at most 8 addresses. An empty value means that the lookup failed for another reason. Then the answer has no `rewrite`.
- A browser cannot do this check: a script cannot read the answer of a DNS lookup.

### Second half of the IPv6 address

An IPv6 address has two halves of 64 bits. The provider gives the first half. The device chooses the second half, the interface ID.

| Type | Rule | Meaning |
| --- | --- | --- |
| `hardware` | Bytes 4 and 5 of the interface ID are `ff:fe` (EUI-64). | The address contains the hardware address (MAC) of the device. Websites can recognize the device in other networks. Turn on the privacy extensions of the system. |
| `manual` | The first 48 bits of the interface ID are zero, for example `::1`. | A short address, set by hand or by a DHCPv6 server. This is common for servers. |
| `random` | All other addresses. | The device probably uses privacy extensions (RFC 8981) or a stable random address (RFC 7217). |

netvet does not show the hardware address and does not look up the maker of the device.
The rule sees only the form of the address. A random address can still stay the same for a long time.

### Proxy headers

A proxy between your program and netvet often adds headers, for example `Via` or `X-Forwarded-For`. The row "Proxy headers" and the field `request.proxy_headers` of `GET /v1/me` show them.

- Over HTTPS, a proxy can add headers only if it opens the encryption. So a proxy header over HTTPS is a sign of TLS interception, for example by a company proxy or an antivirus.
- A program can also send these headers itself. So the page says "probably".
- netvet checks `Via`, `Forwarded`, `X-Forwarded-For`, `X-Forwarded-Host`, `X-Forwarded-Proto`, `X-Real-IP`, `True-Client-IP`, `CF-Connecting-IP`, `X-Client-IP`, `Client-IP`, `X-Cluster-Client-IP`, `X-Originating-IP`, `Fastly-Client-IP`, `X-ProxyUser-IP` and `X-BlueCoat-Via`.
- The web server of netvet changes some of these headers. It keeps a copy of the values of your program, so netvet shows the values that your program sent.

### Certificate check

A company proxy or an antivirus can open the TLS connection. It then shows your program its own certificate instead of the certificate of netvet. `GET /v1/me` names the real certificate in `tls_certificate`. A client without a browser can compare it:

```sh
pin=$(curl -s https://netvet.me/v1/me | sed -n 's/.*"public_key_sha256":"\([^"]*\)".*/\1/p')
curl -s -o /dev/null --pinnedpubkey "sha256//$pin" https://netvet.me/ip && echo "same certificate" || echo "another certificate: a proxy opens TLS"
```

| Field | Meaning |
| --- | --- |
| `sha256` | SHA-256 of the certificate, in lower case hex. `openssl x509 -fingerprint -sha256` shows it with colons. |
| `public_key_sha256` | SHA-256 of the public key, in base64, for `curl --pinnedpubkey`. |
| `not_after` | The end of the validity. |
| `checked_at` | When netvet read the certificate. |

- netvet reads its certificates every 2 minutes from its own web server. After a renewal, the check can be wrong for at most 2 minutes.
- A proxy that opens TLS usually does not change the body of an answer. A proxy that changes it can hide itself from this check.
- The page cannot do this check: a script in the browser cannot read the certificate.

### Summary for agents

`GET /v1/me` has the object `summary`. It says in one sentence how websites probably treat the address. The page does not show it, because its rows show the same facts.

| `kind` | Rule | Example of `text` |
| --- | --- | --- |
| `tor_exit` | The address is a Tor exit. | "Tor exit. Many websites block Tor or show a captcha." |
| `cloud` | The network is a known cloud. | "Cloud network (Amazon Web Services). Many websites block or challenge requests from cloud networks." |
| `hosting` | The network is a known hosting provider. | "Hosting network (Hetzner). Many websites block or challenge requests from hosting networks. VPNs and proxies often use them." |
| `cdn` | The network is a known CDN. | "CDN network (Cloudflare). The request probably comes through a proxy or a VPN service of this provider." |
| `other` | The network is not in the list. | "AS3320 is not in netvet's list of hosting, cloud and CDN networks. It is probably an internet provider or a company network. Websites usually treat it as an ordinary visitor." |
| `unknown` | No route contains the address. | "netvet does not know the network of this address." |

With RPKI `invalid`, the text adds: "The route of this address is RPKI invalid. Some networks drop its packets."

## IPv4 and IPv6

One connection uses only one IP version. So a small script on the page asks the other host name:

| Name | IP version |
| --- | --- |
| `netvet.me` | IPv4 and IPv6 |
| `v4.netvet.me` | Only IPv4 |
| `v6.netvet.me` | Only IPv6 |

The script waits at most 5 seconds. Without JavaScript, the page shows a link to the other host name.
If IPv4 and IPv6 use different networks, the page says: "This can be normal. If you use a VPN, one version possibly does not go through the VPN."

## Requests

| Request | Answer |
| --- | --- |
| `GET https://netvet.me/` | The page |
| `GET https://netvet.me/ip` | Only the address as text, with a line break at the end |
| `GET https://netvet.me/v1/me` | The facts as JSON |
| `GET https://netvet.me/v1/me/network?ip=<address>` | The same facts for another address, without `request`. For the WebRTC test. |
| `GET https://netvet.me/v1/me/dns?token=<token>` | The resolvers of the DNS test and its `result`. A token has 12 to 32 characters of `a`–`z` and `0`–`9`. The resolvers stay 2 minutes in memory. |
| `GET https://netvet.me/tz.json` | The country of each time zone, for the script of the page |

`v4.netvet.me` and `v6.netvet.me` answer the same requests.

Example for `GET /v1/me` (shortened):

```json
{
  "ip": "2001:db8::211:22ff:fe33:4455",
  "version": 6,
  "network": { "prefix": "2001:db8::/32", "asn": 64500, "name": "EXAMPLE-AS Example Ltd, DE", "country": "DE", "size": { "ipv4_prefixes": 12, "ipv4_addresses": 65536, "ipv6_prefixes": 3, "top_percent": 5 }, "other_origins": [] },
  "rpki": "valid",
  "network_type": null,
  "tor_exit": null,
  "ipv6_interface": "hardware"
}
```

- An unknown value is `null`.
- `network.country` is `null` if the list has no country for the network.
- `network.size` is `null` if a routing table is missing. `top_percent` is 1, 5, 25 or `null`: the rank of the AS by IPv4 addresses among all AS with IPv4 routes. The page does not show it.
- `ipv6_interface` exists only for an IPv6 address.
- `tor_exit` is `null` for an IPv6 address that is not in the list, because the list has only IPv4 addresses.
- The object `request` has the facts of "Your request". An AI agent can see what websites see of its requests.
- Each answer has `Cache-Control: no-store`.
- The limit of the API applies: 30 requests each minute. See [for AI agents](for-agents.md#rules).

The [OpenAPI file](https://netvet.sh/openapi.json) describes all fields.
