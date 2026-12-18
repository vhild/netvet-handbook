# Security

Please report a security problem of netvet by email to contact@netvet.sh. Do not open a public issue.

Describe the problem and the steps to see it. netvet answers as soon as possible.

## Protection of the website

- All pages use HTTPS. `netvet.sh` sends HSTS for one year.
- Each answer has `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin` and `X-Frame-Options: DENY`.
- The pages have a Content Security Policy. It allows only the own scripts and styles of netvet, by their hashes, and no other sites.
