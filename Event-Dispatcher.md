When user code registers to a network event, it could provide an optional filter for the packets it's interested in. This enables the event dispatcher to send only the relevant events to the registering callback. Currently two packet filtering techniques are being considered:

-	bit masking between the packets and a byte array
-	transforming packets to std::string and use regular expressions
Theoretically the first should be faster, the second should be more flexible.

When registering, an IP,  port filter should be also possible.

Packets then are transformed to their relevant struct/class/array/map representation.