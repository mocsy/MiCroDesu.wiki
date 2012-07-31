The packet parser in the whole life-cycle of a packet: 
![microdesu packet logic activity diagram](http://img259.imageshack.us/img259/7519/packetlogic.png)
* Packet Reader

Hides where the packet comes from, for UDP it may be an actual datagram, for TCP stream data will be delimited by either a configurable delimiter, or by a packet header like defined in RFC2126 
* Packet Parser

The packet parser is a complementary component to the Even Dispatcher.
In essence it translates low level byte arrays to structs/classes which are easier to work with in user code.
* Event Dispatcher

Calls the user registered callback if any, or registers the packet to the mailbox, or drops the packet if none of these are defined.
* Event Receiver

Receives a call from user code send out a packet
* Packet Generator

Generates a packet from a struct sent by the user code
* Packet Writer

Writes the packet to the socket/stream