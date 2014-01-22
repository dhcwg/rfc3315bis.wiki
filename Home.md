Welcome to the rfc3315bis wiki!

This page is a scratch pad for things that should be fixed in RFC3315bis.

Currently things are listed in no particular order.

1. See draft-ietf-dhc-dhcpv6-stateful-issues
2. Unify status codes in IA_NA (top level) and IA_PD (within IA_PD response)
3. Clarify requesting nested options (proposal: just use top level ORO, draft-mrugalski-dhc-dhcpv6-suboptions-04) [see ticket #38]
4. http://www.ietf.org/mail-archive/web/dhcwg/current/msg13557.html - Ole's comment about prefix delegation
5. Tomek's comments on stateful-issues draft sent to DHC WG, 2012-04-08, together with Ole's responses.
6. RFC7083: Add a text that SOL_MAX_RT and INF_MAX_RT should be processed by clients even if status code indicates failure.
7. RFC6977: dhc-triggered-reconfigure: This document updates RFC 3315 (DHCPv6) by making explicit the implicit requirement that relay agents not modify the content of encapsulation payloads as they are relayed back toward clients.
8. Specify minimum DUID size (size 0 is stupid, but is it legal?) (ticket #39)
9. Montonically increasing used in couple places allow constant functions. (see errata 3474 to RFC3118) (ticket #11)
10. Wording: sub-options => encapsulated option (ticket #40)
11. Unify 3315 + 3633 (PD) + 3736 (stateless DHCPv6)
12. Explain what M (IA, TA, PD) and O (every other option) bits mean. (ticket #41)
13. Rename "DHCP Option Codes" registry to "DHCPv6 Option Codes" (http://www.ietf.org/mail-archive/web/dhcwg/current/msg14499.html) (ticket #42)
14. Unknown message (draft-ietf-dhc-dhcpv6-unknown-msg-01) handling by relays
15. size of key id in delayed-auth (21.4.1) is not defined (assumed 4) (ticket #43)
16. clarify that status code is optional if status = 0 (success) (ticket #44)
17. FF05::1:3 seems to be obsolete as RFC3879 deprecated site-local addrs) (need to confirm this)