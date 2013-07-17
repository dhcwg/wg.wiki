This is a working page for developing the IETF-87 (Berlin) DHC WG Agenda.

# DHC WG Meeting Agenda

Requests for time (presentations):

1. Administrivia

   Time: 10 min

1. DHC Re-Charter and DHCP Directorate (co-chairs and AD)

   Time: 30 min (more?)

1. Sunset4/DHC Joint meeting recap

   Time: 10 min

1. DHCPv6 Options guideline (tomek will be present)

   Tomek: 10 min

1. [REMOVE?] Ralph Droms - draft-ietf-dhc-dhcpv6-solmaxrt-update.

 To discuss:
  * elapsed time option
  * send "small integer number" of Solicit and Information-request messages at max retry time instead of just one

 Out of scope for this document, but of interest to the WG:
  * details about energy-conserving Solicit and Information-request
  * generally reviewing DHCPv6 for energy conservation

   Time: 10 min (source: Bernie's guess)

1. [REMOVE?] Ralph Droms - draft-ietf-dhc-container-opt, we *might* want a short slot to explain how we have addressed the concerns from the previous IESG review.

   Time: 10 min (source: Bernie's guess)

1. Bernie Volz - draft-ietf-dhc-stateful-issues - Review proposed Rebind changes.

  Time: 10 min

1. Qi Sun - draft-ietf-dhc-dhcpv4-over-dhcpv6 - Summary: This is an outcome of Orlando DHC meeting on configuring IPv4 over IPv6 network. DHC WG has reached the consensus on working on the mechanism.

  Time: 10 min

1. Qi Sun - draft-ietf-dhc-dhcpv6-unknown-msg - Summary: This draft talks about how a DHCPv6 node deals with unknown DHCPv6 messages.

  Time: 5 min

1. Branimir Rajtar - draft-ietf-dhc-v4configuration

  Time: 10 min

1. Ian Farrer - draft-farrer-dhc-shared-address-lease-00 (Dynamic Allocation of Shared IPv4 Addresses using  DHCPv4 over DHCPv6).

  Time: 10 min

1. Prashanth Patil - draft-wing-dhc-dns-reconfigure - Summary: One solution to avoid unnecessary NAT64 is to influence the host's DNS server selection to use DNS64 when IPv6-only, and use normal DNS when dual-stack.  This I-D proposes a mechanism for such influence, using DHCPv6. (Requested by Dan Wing.)

   Time: 10-15 min

1. Sheng Jiang - draft-jiang-dhc-sedhcpv6.

  Time: 10 min

1. Shwetha Bhandari - draft-bhandari-dhc-class-based-prefix.

  Time: 10 min

1. Li Xue - draft-xue-dhc-dynamic-gre

  Time: 10 min (if time permits)

1. Behcet Sarikaya - draft-sarikaya-dhc-vxlan-multicast

  Time: 10 min (if time permits)

# Joint DHC/SUNSET4 Meeting Agenda

This is mostly to discuss draft-perreault-sunset4-noipv4 (it may be connected to dhcpv4-over-dhcpv6 as a signal that the client should use this for provisioning v4?)

Wes writes:

"I am working on a general presentation that will hopefully explain the problem and the reason for the joint meeting (~10 min + discussion). I think it'd be useful to start there to frame the discussion, and then move into specific drafts. I'll circulate a draft version of the deck among this group for comment once I have one completed in the next week or two.

You are correct that we should discuss the first two drafts below, and that the second two are not really relevant. Andrew has been in contact with us, and we'll review his draft during the separate Sunset4 session.

I think it makes sense to review the drafts from DHC that discuss configuring IPv4 hosts over IPv6 and vice versa.

1. draft-ietf-dhc-dhcpv4-over-dhcpv6
1. draft-ietf-dhc-dhcpv4-over-ipv6
1. draft-ietf-dhc-v4configuration
1. draft-sun-dhc-dhcpv6-opt-v4config

The reason I think this would be helpful is in the context that if we are going to put together a set of DHCP options or implementations to do this kind of cross function, we should only do it once, and include any changes necessary to manage disabling IPv4 or restricting its function as a part of what Sunset4 is doing. It may be that there isn't a lot of overlap or conflict between these efforts, but some coordination will be important. Do you have some thoughts about which of these would or would not be relevant?"

And also - "You may also want to add draft-wing-dhc-dns-reconfigure-01 to the joint discussion agenda."