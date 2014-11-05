This is a working page for developing the IETF-91 (Honolulu) DHC WG Agenda & Status Update.

WG Session Date & Time: Thursday November 13, 1640-1910 HST, Kahili 1/2 (subject to change)

## DHC WG Meeting Agenda (DRAFT AGENDA)

    DHC WG Agenda for IETF-91 (Honolulu)

    Date: Thursday November 13, 1640-1910 HST, Kahili 1/2
    Chairs: Tomek Mrugalski & Bernie Volz
    Secretary: Sheng Jiang
    Presentations materials: https://datatracker.ietf.org/meeting/91/materials.html#wg-dhc

     1. Co-Chairs - Administrativia (Agenda Bashing, WG Status, ...) - 10 minutes
     2. Tomek Mrugalski, DHCPv6bis Update (draft-dhcwg-dhc-rfc3315bis) - 15 minutes
     3. Tomek Mrugalski, DHCP privacy considerations - 20 minutes
        Drafts: draft-jiang-dhc-dhcp-privacy and draft-krishnan-dhc-dhcpv6-privacy
     4. Marcin Siodelski and Bernie Volz - draft-ietf-dhc-dhcpv6-stateful-issues - 15 minutes
     5. Qi Sun - draft-cui-dhc-dhcp4o6-active-leasequery - 10 min
     6. Fred L. Templin - draft-templin-aerolink - 15 minutes

     Last Updated: November 5, 2014

## DHC WG Meeting Agenda REQUESTS

### WG Status and Administration - 15 minutes (keep short!)

Discuss recent and upcoming WGLCs - request volunteers to review!

Requested by: co-chairs

### DHCPv6Bis update - 15 minutes

* Name: DHCPv6Bis update
* I-D: draft-dhcwg-dhc-rfc3315bis-02
* Time: 15 mins
* Presenter: TBD
* Goal: Briefly present more important resolved issues, discuss outstanding open issues, ask for adoption
* Requested by Tomek

### DHCP privacy considerations - 20 minutes

* Name: DHCP privacy considerations
* I-D: draft-krishnan-dhc-privacy-00 (unpublished yet)
* Time: 20 mins
* Goal: Present summary of the privacy problems, discuss other aspects, decide on roadmap (this is strictly problem analysis so far, need to start taking about steps into mitigation/solution space)
* Requested by Tomek

This presentation will cover krishnan-dhc-privacy, which may be renamed to better express that it's about v6 only and possibly complementary I-D about v4, if we manage to write it in time. Privacy considerations seems to be a hot topic, so realistically speaking 20 minutes may be a bit short.

### draft-ietf-dhc-dhcpv6-stateful-issues - 15 minutes

* Name of session:   DHCPv6 Stateful Issues Draft Update
* Name of draft:     draft-ietf-dhc-dhcpv6-stateful-issues
* Time Requested:    20 minutes
* Presenter Names:   Marcin Siodelski and Bernie Volz
* Brief Description: Discuss the major changes in the (coming) new version and initiate debate as needed to expedite resolving any concerns in order to go to WG last-call (either with the new version or the next). This work is also critical for DHCPv6bis.
* Requested by Bernie

### draft-templin-aerolink - 15 minutes

* Name of draft: draft-templin-aerolink
* Time requested: 15 minutes
* Presenter name: Fred L. Templin (fred.l.templin@boeing.com)
* Brief Description: The presentation will discuss the AERO DHCPv6 service model. The goal is to provide information to the community and to get feedback as to whether the service model is consistent with the normative standards (RFC3315, RFC3633). Also to discuss implications for other dhc working group items, including RFC3315(bis) and Secure DHCPv6.
* Requested by Fred (fred.l.templin@boeing.com)

### draft-cui-dhc-dhcp4o6-active-leasequery - 10 min

* Name of session: DHCP4o6 Active Leasequery
* Name of draft(s): draft-cui-dhc-dhcp4o6-active-leasequery-00
* Time requested: 10 mins
* Presenter name(s): Qi Sun
* Brief description: It's a new individual draft on active leasequery extension for DHCP4o6 (RFC7341). We'd like to hear comments from the WG about whether it's a desirable work and could be moved forward in this WG.
* Requested by Cong Liu (gnocuil@gmail.com)

## DHC WG Status Update


### New RFCs Published/Pending

Published:

* RFC 7283, Handling Unknown DHCPv6 Messages
* RFC 7341, DHCPv4-over-DHCPv6 (DHCP 4o6) Transport

In RFC-Editor Queue:

None

At IESG:

* draft-ietf-dhc-dhcpv6-load-balancing-02 - Needs AD action to move forward to IESG
* draft-ietf-dhc-dhcpv6-active-leasequery-01 - Waiting for revised ID as AD review raised some issues (also holding up draft-ietf-dhc-dhcpv4-active-leasequery)

## Working Group Last Calls / Adoptions Completed

* draft-gont-dhc-stable-privacy-addresses - Adopted and published as draft-ietf-dhc-stable-privacy-addresses
* draft-ietf-dhc-addr-registration-07 - Failed WGLC
* draft-ietf-dhc-topo-conf-03 - Failed WGLC, comments received, awaiting update and then likely 1 week WGLC
* draft-ietf-dhc-dynamic-shared-v4allocation-02 - Pending WGLC Results
* draft-ietf-dhc-sedhcpv6-04 - Pending WGLC Results

## Other WG Documents Status

* draft-ietf-dhc-access-network-identifier-04 - Start WGLC after draft-ietf-dhc-dhcpv6-stateful-issues
* draft-ietf-dhc-dhcpv6-failover-design-04 - Kim working on revised documents as per discussion with AD
* draft-ietf-dhc-dhcpv6-stateful-issues-08 - Start WGLC after IETF-91
* draft-ietf-dhc-stable-privacy-addresses-00 - Newly adopted; next steps?

## Related Documents Status

* draft-cui-dhc-dhcp4o6-active-leasequery-00 - Presentation later		
* draft-dhcwg-dhc-rfc3315bis-03	- Presentation later
* draft-donley-dhc-cer-id-option-04 - Likely for homenet WG to adopt?
* draft-jiang-dhc-dhcp-privacy-00 - Presentation later
* draft-krishnan-dhc-dhcpv6-privacy-00 - Presentation later	
* draft-que-dhc-dns-multi-dhcp-servers-00
* draft-sarikaya-dhc-dhcpv6-raoptions-sadr-00 - Another attempt at routing options in DHCPv6
* draft-wkumari-dhc-capport-05	
* draft-xue-dhc-dynamic-gre-03
* draft-zhang-dhc-dhcpv6-failure-detection-00

## Recharter

Completed - approved by IESG. Minor changes - removed completed items, fixed one mistake.