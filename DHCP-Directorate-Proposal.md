The main purpose of the DHCP directorate is to handle review of options proposed within the IETF by working groups or individual submissions. Ideally the DHCP directorate is involved before an internet-draft goes to the IESG (i.e., as part of question 12 of the shepherd template).

Questions to be answered when an internet-draft proposes a DHCPv6 or DHCPv4 option or options:

1. Is the option "simple"?

A. Is the option a "other configuration option" (see below for definition)?

B. Does the option use an encoding outlined in the "Guidelines for Creating New DHCPv6 Options" internet-draft/RFC?

If the answer is yes to BOTH, the document should be sent for review to the DHCP directorate.

A "other configuration option" is one that a client specifies in the Option Request Option (ORO) or Parameter Request List (PRL) in a request (the client is also allowed to provide the option with value(s) as a hint to the server as to the value(s) the client may want) and the server sends back the configured value(s), if any. A "other configuration option" does not require any special processing on the Relay Agent or Server.

If the answer is yes, the document should be sent for review to the DHCP directorate.

2. Is the DHC WG active?

If the answer is yes, the document should be reviewed by the DHC WG.

If the answer is no, the DHCP Directorate should review the document.