This is a working page for developing the IETF-89 (London) DHC WG Agenda & Status Update.

WG Session Date & Time: MONDAY, March 3, 2014, 0900-1130 (subject to change)

## DHC WG Meeting Agenda (DRAFT AGENDA)

    ** DRAFT ** DHC WG Agenda for IETF-89 (London)

    MONDAY, March 3, 2014, 0900-1130
    Chairs: Tomek Mrugalski & Bernie Volz
    Presentations materials: https://datatracker.ietf.org/meeting/89/materials.html#wg-dhc

     1. Co-Chairs - Administrativia (WG Status & Agenda Bashing) - 10 minutes
     2. Tomek Mrugalski - RFC-3315bis Issues (draft-dhcwg-dhc-rfc3315bis) - 20 minutes
     3. Tomek Mrugalski - draft-ietf-dhc-dhcpv6-failover-design - 10 minutes
     4. Tomek Mrugalski - draft-ietf-dhc-topo-conf - 5 minutes
     5. Sheng Jiang - draft-ietf-dhc-sedhcvp6 - 10 minutes
     6. Bernie Volz (for Andre Kostur) - DHCPv6 Load Balancing - 10 minutes
     7. Bernie Volz - draft-ietf-dhc-dhcpv6-stateful-issues - 10 minutes
     8. Sheng Jiang - draft-jiang-dhc-stateless-reconfiguration - 15 minutes
     9. Michael Kloberdans - draft-donley-dhc-cer-id-option - 5 minutes
    10. Daniel Migault - draft-mglt-homenet-naming-architecture-dhc-options - 10 minutes
    11. Qi Sun / Ian Farrer - draft-csf-dhc-dynamic-shared-v4allocation - 10 minutes
    12. Qi Sun / Ian Farrer - draft-fsc-dhc-dhcp4o6-saddr-opt - 5 minutes

* Draft name: DHCPv4 over DHCPv6 Source Address Option
* Presenter: Qi Sun / Ian Farrer

    Last Updated: Feb. 20, 2014 (Subject to Change)

## DHC WG Meeting Agenda REQUESTS

### WG Status and Administration - 10 minutes (keep short!)

Requested by: co-chairs

### RFC-3315bis Issues - 20 minutes

Requested by: Tomek and DHCPv6bis team

Quick update on status and discussion of issues that need resolution.

### draft-ietf-dhc-dhcpv6-failover-design - 10 minutes

Requested by: Tomek and Kim (Tomek to present)

Update WG on Ted's review of this document and plans for new document(s).

### draft-ietf-dhcpv4-over-dhcpv6 - 10 minutes [DROP / PASSED WGLC]

* Draft name: DHCPv4 over DHCPv6 Transport
* Presenter: Qi Sun
* Time slot: 10 min
* Why: Need to discuss the updates according to the issue tracker.

### Secure DHCPv6 - Sheng - 10 mins
* Draft name: draft-ietf-dhc-sedhcpv6-00
* Presenter: Sheng Jiang
* Time slot: 10 min
* Why: 
* Mail from Sheng from 2014-01-21

### draft-jiang-dhc-stateless-reconfiguration - 15 minutes
* Draft name: draft-jiang-dhc-stateless-reconfiguration
* Presenter: Sheng Jiang
* Time slot: 15 min
* Why: In Vancouver, the working group have confirmed the requirements and interests. We would like to discuss our designed solution in London

### draft-ietf-dhc-dhcpv6-stateful-issues - 10 minutes

* Draft name: draft-ietf-dhc-dhcpv6-stateful-issues
* Presenter: Bernie VOlz
* Time slot: 10 min
* Why: WGLC failed; need to determine next steps. The main goal will be to:
 * Determine if there is sufficient interest to continue this work or abandon it.
 * For sufficient interest, I think we need least 5 people will need to agree to seriously review the document by March 31st. Note that this is more than just saying "+1" in an email - there are always issues with a document.

### draft-sarikaya-nvo3-dhc-vxlan-multicast -- declined

We received a request for time from Behcet Sarikaya for a short presentation on this draft. Request was declined as now a possible nvo3 draft and should be worked on there (with dhc review once adopted).

Was last presented at IETF-87 - http://www.ietf.org/proceedings/87/slides/slides-87-dhc-0.pdf.

### draft-donley-dhc-cer-id-option - 5 minutes

We received a request for 5 minutes from Michael Kloberdans.

Was last presented at IETF-85 - http://www.ietf.org/proceedings/85/slides/slides-85-dhc-9.pdf.

### Daniel Migault - draft-mglt-homenet-naming-architecture-dhc-options - 10 minutes

* Daniel Migault, mglt.ietf@gmail.com
* draft-mglt-homenet-naming-architecture-dhc-options
* Will also be presented in homenet
* 10 minutes

### Qi Sun - draft-csf-dhc-dynamic-shared-v4allocation - 10 minutes

* Draft name: Dynamic Allocation of Shared IPv4 Addresses
* Presenter: Qi Sun / Ian Farrer
* Time: 10 min
* Reason: This document describes the extension to a DHCPv4 server to support dynamic allocation of a shared IPv4 address and defines a DHCPv4 option for PSID assignment. It is an important part for the A+P transition technologies.

### Qi Sun - draft-fsc-dhc-dhcp4o6-saddr-opt - 5 minutes

* Draft name: DHCPv4 over DHCPv6 Source Address Option
* Presenter: Qi Sun / Ian Farrer
* Time: 5 min
* Reason: This draft is defines a DHCPv6 option to inform the server about the client's IPv6 address to which the IPv4 configuration parameters are bound. It can be seen as an extension to DHCPv4 over DHCPv6, which makes the server has the precise IPv4-IPv6 binding information. It needs the wg to discuss the working mode of this mechanism, etc. 

## DHC WG Status Update
### New RFCs Published/Pending

Published:

* RFC 7083, Modification to Default Values of SOL_MAX_RT and INF_MAX_RT

In RFC-Editor Queue:

* draft-ietf-dhc-option-guidelines-17

At IESG:

* draft-ietf-dhc-dhcpv6-unknown-msg - Several discuss issues; updated draft published

### Working Group Last Calls / Adoptions Completed

* draft-ietf-dhc-dhcpv6-failover-design - Submitted to AD for publication in Oct 2013, AD has issues and plan is to rework this document
* draft-ietf-dhc-dhcpv4-over-dhcpv6 - WGLC passed (on to AD)
* draft-ietf-dhc-v4configuration - WGLC passed (on to AD)
* draft-ietf-dhc-dhcpv6-stateful-issues - WGLC (failed)
* draft-ietf-dhc-dhcpv6-active-leasequery - Adopted & WGLC 
* draft-ietf-dhc-dhcpv4-active-leasequery - Adopted & WGLC
* draft-ietf-dhc-conn-status (was draft-wing-dhc-dns-reconfigure) - Adopted

### Other Items
* Looking for co-authors to dhcpv6-load-balancing? 
* Revive topo-conf (quick update and WGLC), Tomek will handle
* Revive DHCPv6 load balancing, Andre Kostur will do (Bernie to present)
* Expect to issue WGLC after London IETF for draft-ietf-dhc-addr-registration (see mail from Suresh, 2014-02-17)
* Looking for document shepherd volunteers. (Thanks to Sheng for volunteering and shepherding!)
* draft-ietf-dhc-access-network-identifier-02 published, Sri plans to request WGLC (see mail from Sri, 2014-01-20)

