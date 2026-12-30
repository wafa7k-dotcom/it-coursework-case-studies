# The Domain Name System and Its Security

Summary of a team presentation for COE351.

**Main idea:** DNS turns names such as `example.com` into IP addresses. It was designed without encryption or proof that an answer is genuine, and later standards added both.

## Timeline

| Year | Event |
|---|---|
| 1983 | First DNS specifications (RFC 882, RFC 883) |
| 1987 | The core standards (RFC 1034, RFC 1035) |
| 1997 | Dynamic updates (RFC 2136) and the first DNSSEC specification (RFC 2065) |
| 2005 | Current DNSSEC standards (RFC 4033 to 4035) |
| 2008 | Dan Kaminsky's cache poisoning attack is made public |
| 2016 | DNS over TLS (RFC 7858) |
| 2018 | DNS over HTTPS (RFC 8484) |

Four dates in the original slides were wrong (RFC 2136, 2065, 7858 and 8484). They are corrected here.

## What each protection does

| Protection | Proves the answer is genuine | Hides the query |
|---|---|---|
| DNSSEC | Yes | No |
| DNS over TLS / HTTPS | No, it only protects the link to the resolver | Yes, from others on the network |

They solve different problems, so using both is better than choosing one. The resolver itself can still see the queries.

## Team

Najd Mohammad Aljaloud and Wafaa Alluhidan. Supervised by Dr. Dina M. Ibrahim.
