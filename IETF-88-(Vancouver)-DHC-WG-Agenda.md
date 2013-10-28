This is a working page for developing the IETF-88 (Vancouver) DHC WG Agenda & Status Update.

WG Session Date & Time: Tuesday, November 5, 0900-1130 PST

## DHC WG Meeting Agenda (DRAFT AGENDA)

    DHC WG Agenda for IETF-88 (Vancouver)

    Tuesday, November 5, 0900-1130 PST
    Chairs: Tomek Mrugalski & Bernie Volz
    Presentations materials: https://datatracker.ietf.org/meeting/88/materials.html#wg-dhc

    1.  Co-Chairs - Administrativia (WG Status & Agenda Bashing) - 10 minutes
    2.  Tomek Mrugalski - RFC-3315bis Design Team Formation - 20 minutes
    3.  Qi Sun - DHCPv4 over DHCPv6 Transport - 10 minutes
        draft-ietf-dhc-dhcpv4-over-dhcpv6
    4.  Ian Farrer - v4configuration - 15 minutes
        draft-ietf-dhc-v4configuration
    5.  Shwetha Bhandari - DHCP access network identifier - 10 minutes
        draft-ietf-dhc-access-network-identifier
    6.  Sheng Jiang - Secure DHCPv6 - 10 minutes
        draft-jiang-dhc-sedhcpv6
    7.  Qi Sun - Handling Unknown DHCPv6 Messages - 5 minutes
        draft-ietf-dhc-dhcpv6-unknown-msg
    8.  Suresh Krishnan - Address Registration - 10 minutes
        draft-ietf-dhc-addr-registration
    9.  Sheng Jiang - Stateless Reconfiguration - 15 minutes
        draft-jiang-dhc-stateless-reconfiguration
    10. Kim Kinnear - DHCPv6 Active Leasequery - 10 minutes*
        draft-raghuvanshi-dhc-dhcpv6-active-leasequery
    11. Shwetha Bhandari - DNS Reconfigure - 10 minutes*
        draft-wing-dhc-dns-reconfigure
    12. Alexandru Petrescu - Route Problem at Relay during DHCPv6 Prefix
        Delegation - 10 minutes*
        draft-petrescu-relay-route-pd-problem
    13. Daniel Migaul - homenet Naming Architecture Options - 5 minutes*
        draft-mglt-homenet-naming-architecture-dhc-options

    * There may be insufficient time for these presentations.

    Last Updated: October 28, 2013 (Subject to Change)

## DHC WG Meeting Agenda REQUESTS

### WG Status and Administration - 10 minutes (keep short!)

Requested by: co-chairs

### RFC-3315bis Design Team formation - 20 minutes

Requested by: Tomek

I'd like to request a 20 minutes slot for RFC3315bis work. There's no draft yet. I will be the presenter. This time is needed, because 3315bis is in the charter and advancement of the DHCPv6 protocol is one of primary goals of this WG.

This will be more or less a follow-up discussion to the discussion that will happen soon on the mailing list (will send out an initial proposal in couple days). I'd like to discuss the following issues:

* clarify the goal of the 3315bis work
* scope of work:
 * coming up with a list of RFCs and drafts that we want to merge
 * coming up with a proposed list of changes + justifications why they are necessary
* call for volunteers
* work organisation (a "design" or "editors" team? where to store intermediate draft revisions?)

### Route Problem at Relay during DHCPv6 Prefix Delegation - 10 minutes

Requested by: Alexandru Petrescu <alexandru.petrescu@gmail.com>

* Title: "Route Problem at Relay during DHCPv6 Prefix Delegation"
* Authors: under discussion, committed M. Boucadair, L. Yeh and A. Petrescu.
* Time needed: 5-10 min.
* Why time needed: because several diverging opinions were expressed with respect to the problem form, and to the kind of solution (draft-stenberg, snoop-or-not, routing protoocol).  We already discussed publicly, but in private people seem to diverge.
* link: http://tools.ietf.org/html/draft-petrescu-relay-route-pd-problem-00 

### DHCP access network identifier - 10 minutes

Requested by: Shwetha Bhandari <shwethab@cisco.com>

We need 5 mins slot to present the revision we are planning on draft-ietf-dhc-access-network-identifier-00.txt and request for feed back.

* Draft name or topic – DHCP access network identifier
* Who will present – Shwetha Bhandari
* How much time is needed – 5 mins
* Why is time needed (tell us why you can’t get what you need by posting on the mailing list) and what will be covered – We will start the discussion on –01 on the mailer. If there is sufficient feedback received over the mailer to progress the draft then this slot can be dropped. IF the mailer is quiet then as it is a wg draft we may want to poll the audience during the meeting to help review this.

We are revising the draft to address offline review comments received for a specific suboption/option to disambiguate it. We will also send the details of change –01 to the wg as soon as we submit the same tentatively end of this week.

### Secure DHCPv6 - 10 minutes

Requested by: Sheng Jiang <jiangsheng@huawei.com>

Yes, I would like to present this in the Vancouver. 10 minutes for presentation should be fine.

###  Stateless Reconfiguration - 15 minutes

Requested by: Sheng Jiang <jiangsheng@huawei.com>

I'd like to request a 15 minutes slot for reconfiguration in stateless DHCPv6 work, as URI below. I will be the presenter. This time is needed, because this is an un-support issue in current stateless DHCPv6. It is definitely in the scope of DHC WG.
 
http://www.ietf.org/internet-drafts/draft-jiang-dhc-stateless-reconfiguration-00.txt
 
The authors would like to get reviews by the WG, particularly on whether this problem are valid. We are also open for discussion regarding to solution design. Several design questions are listed in the document for WG to decide.

### Handling Unknown DHCPv6 Messages - 10 minutes

Requested by: Qi Sun <sunqi.csnet.thu@gmail.com>

* Name: Handling Unknown DHCPv6 Messages
* Presenter: Qi Sun
* Time: 5 min
* Why: This draft describes how a DHCPv6 node handles messages with unkonwn types, which RFC3315 isn't specific about. This document is on the milestone.
* What will be covered: Updates on the definition of the 'valid message', and the text causing debates.

### Address Registration - 10 minutes

Requested by: Sheng Jiang <jiangsheng@huawei.com>

We'd like to request a 10 minutes slot for address registration work, as URI below. Suresh will be the presenter for now. This time is needed, because this is a chartered item and the draft has made magnificent changes from previous version.

http://tools.ietf.org/html/draft-ietf-dhc-addr-registration

The authors would like to call comments and reviewers for the current version.

### DHCPv6 Active Leasequery - 10 minutes

Requested by: Dushyant Raghuvanshi <draghuva@cisco.com>

We would need 10-15 min to present the idea proposed in draft-raghuvanshi-dhc-dhcpv6-active-leasequery-00. Either Bernie Volz or Kim Kinnear will be the presenter. The time is needed to describe the idea proposed in the draft and get feedback on the same.

### DNS Reconfigure - 10 minutes

Requested by: Prashanth Patil (praspati) <praspati@cisco.com>

We'd like a slot for draft-wing-dhc-dns-reconfigure:
* Draft name or topic - DHCPv6 Dynamic Reconfiguration, draft-wing-dhc-dns-reconfigure
* Who will present – Shwetha Bhandari
* How much time is needed – 10 min
* Why is time needed – Previous version of the draft was discussed on the mailing list. Lot of comments received, both on the mailing list and at the joint Sunset4/DHC session in Berlin. The revised version incorporates feedback received.

### DHCPv4 over DHCPv6 Transport - 10 minutes

Requested by: Qi Sun <sunqi.csnet.thu@gmail.com>

* Name: DHCPv4 over DHCPv6 Transport
* Presenter: Qi Sun
* Time: 10 min
* Why: This draft describes a mechanism about configuring IPv4 over IPv6 network, and it's on the milestone of the wg. 
* What will be covered: The issues raised during/after the Berlin meeting will be discussed. 
* Link: http://datatracker.ietf.org/doc/draft-ietf-dhc-dhcpv4-over-dhcpv6/

### v4configuration - 15 minutes

Requested by: Ian Farrer <ianfarrer@gmx.com>

* Time: 15 mins
* Draft: http://datatracker.ietf.org/doc/draft-ietf-dhc-v4configuration/
* Presenter: Ian Farrer
* What will be covered: Progressing ongoing, unresolved mailing list discussions

### homenet naming architecture dhcp options - 5 minutes

Requested by: Daniel Migault <mglt.ietf@gmail.com>

If time permits and if you believe it is useful in the DHC WG, we would like to present http://www.ietf.org/internet-drafts/draft-mglt-homenet-naming-architecture-dhc-options-00.txt.

Our goal for the presentation is to get comments from the DHCP WG community to properly design these options. If you think a face to face discussion can replace that, it is fine to me.

## DHC WG Status Update

### Recharter Completed

The new charter and new milestones are now operational.

### New RFCs Published/Pending

Published:
* RFC 7031, DHCPv6 Failover Requirements
* RFC 7037, RADIUS Option for the DHCPv6 Relay Agent

In RFC-Editor Queue:
* draft-ietf-dhc-dhcpv6-solmaxrt-update, Modification to Default Values of SOL_MAX_RT and INF_MAX_RT

At IESG:
- draft-ietf-dhc-dhcpv6-failover-design, DHCPv6 Failover Design
- draft-ietf-dhc-option-guidelines, Guidelines for Creating New DHCPv6 Options

### Working Group Last Calls / Adoptions Completed

- draft-ietf-dhc-dhcpv6-failover-design [WGLC]
- draft-ietf-dhc-option-guidelines [WGLC]

### Other Items

Related work:
- OPSEC planning to WG LC "DHCPv6-Shield: Protecting Against Rogue DHCPv6 Servers", draft-ietf-opsec-dhcpv6-shield