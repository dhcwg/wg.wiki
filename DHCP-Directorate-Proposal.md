Note: Much of this is taken from http://www.ietf.org/iesg/directorate/routing.html, with modifications.

Note: The following, from the current DHC WG Charter, is not part of the DHCP Directorate Proposal but is important in developing this proposal as we'd like to move this option review to the DHCP Directorate but continue to allow the DHC WG to develop some options:

> The DHC WG is responsible for reviewing DHCP options or other 
extensions (for both IPv4 and IPv6). The DHC WG is expected to review 
all proposed extensions to DHCP to ensure that they are consistent 
with the DHCP specification and other option formats, that they do not 
duplicate existing mechanisms, etc. Generally speaking, the DHC WG 
will not be responsible for evaluating the semantic content of 
proposed options. Similarly, the ownership of specifications typically 
belongs the relevant working group that needs more functionality from 
DHCP, not the DHC WG. The DHC WG coordinates reviews of the proposed 
options together with those working groups. It is required that those 
working groups have consensus to take on the work and that the work is 
within their charter. Exceptionally, with AD agreement, this same 
process can also be used for Individual Submissions originating 
outside WGs.

> However, the DHC WG can in some cases develop its own options that 
relate to either maintenance of existing specifications or 
improvements in the operation of the DHCP infrastructure itself.

# DHCP Directorate

The DHCP Directorate is an advisory group of DHCP experts selected by the Area Directors.

The notion of a directorate is defined in RFC 2418 as follows:

> In many areas, the Area Directors have formed an advisory group or directorate. These comprise experienced members of the IETF and the technical community represented by the area. The specific name and the details of the role for each group differ from area to area, but the primary intent is that these groups assist the Area Director(s), e.g., with the review of specifications produced in the area.

# What Does the Directorate Do?

The main purpose of the DHCP Directorate is to review all documents submitted to the IESG for publication that define new DHCP (DHCPv6 or DHCPv4) options, DHCP messages, or DHCP client, relay agent or server processing. However, the DHCP Directorate will not review documents produced by the DHC WG, as long as that working group is active.

While the DHC WG is active, the DHCP Directorate is responsible for reviewing DHCP options or other extensions (for both IPv4 and IPv6). The Directorate is expected to review all proposed extensions to DHCP to ensure that they are consistent with the DHCP specification and other option formats, that they do not duplicate existing mechanisms, etc. Generally speaking, the Directorate will not be responsible for evaluating the semantic content of proposed options.

> The alternative we didn't like was: __OR, do we want to use something like the following more restrictive definition of what the Directorate can do while the DHC WG is active:__

> In particular when __both__ of the following are true:

> 1. The option(s) use encodings outlined in the "Guidelines for Creating New DHCPv6 Options" internet-draft/RFC.

> 1. The option(s) that are "other configuration options" or communicate information from Relay Agents to Servers.

>  A "other configuration option" is one that a client specifies in the DHCPv6 Option Request Option (Option 6, RFC 3315) or DHCPv4 Parameter Request List (Option 55, RFC 2131) in a request (the client is also allowed to provide the option with value(s) as a hint to the server as to the value(s) the client may want) and the server sends back the configured value(s), if any. A "other configuration option" does not require any special processing on the Relay Agent or Server. DHCPv6 examples include the DNS Servers (option 23, RFC 3646), Domain List (option 24, RFC 3646).

> DHCPv6 examples of communicating information from Relay Agents to Servers include the Remote ID (Option 37, RFC 4649), VSS (Option 68, RFC 6607).

> __End of alternative.__

The tasks performed by the Directorate are:

1. Review all documents submitted to the IESG for publication that have DHCP options, messages, or processing requirements. A review is triggered:
  1. By request for early review (by any AD or by any WG chair)
  1. By a document moving to 'publication requested' state
  1. By entry on the IESG agenda (for other documents)

1. Assist ADs with judgment issues when requested - The ADs may send email to the directorate list when they have issues that they want help with.

# How is Document Review Organized?

1. The DHCP Directorate Coordinator assigns each document that is triggered for review to at least two (2) reviewers and issues a __Review Request__. Authors and contributors to a document must not be assigned. The Review Request will include the document and review deadline.
1. The assigned reviewers must acknowledge and agree to review the document within 72 hours and respond with a "can review by deadline" or "can't review". No reply is interpreted as "can't review".
1. If the Coordinator does not receive "can review by deadline" within 72 hours, the Coordinator selects at least one or two additional reviewers. This process is repeated until at least two reviewers are found.
1. The reviewers provide comments as appropriate (IETF Last Call, Area Director, document authors).
1. The Coordinator may decide to call upon additional reviewers if expected review is overdue or the topic under review is a complex one.

# How is the Directorate Formed?

1. Directorate members are assigned to the Directorate by the Internet Area Directors.
1. There is an expectation that Directorate membership will not be limited to 'old-time DHCP gods from years past'. It is assumed that the Directorate will include younger and newer participants who are interested in 'learning while doing work'.
1. Each assignment is for a three year term, unless the member or Internet Area Director requests a shorter term.
1. The terms are staggered so that approximately 1/3 of the directorate members have their term end each year.
1. When the Directorate is first established members of the Directorate will be assigned either one year, two years, or three years in their first term. 
1. When a member's term expires, the Internet ADs may replace the person whose term expires, may reappoint the same person, or may reduce the size of the Directorate.  There is no expectation that the same person will either want to be returned, or will be returned.
1.  The three year term serves as the limit of the commitment of a Directorate member, but also serves as a way to return Directorate members to the community.
1. In deciding whether to reappoint a member whose term has expired, the Internet ADs may consider the quantity of work that they have done, the ADs' impression of the quality of the work, and the comments from the authors and other Directorate members regarding the reviews.
1. If a member resigns before the member's term expires, the Internet Area Directors may appoint a replacement.
1. The Internet Area Directors may remove a member before the member's term expires, and may appoint a replacement.
1. Internet ADs can assign additional members to the Directorate whenever they want to, subject to willingness of people to serve.
1. Both ADs need to agree in order to assign a member to the Directorate.
1. Both ADs select one of the Directorate members as the DHCP Directorate Coordinator on a yearly basis.