The packet parser in the whole life-cycle of a packet: 
![microdesu packet logic activity diagram](http://img259.imageshack.us/img259/7519/packetlogic.png)
The packet parser is a complementary component to the Even Dispatcher.
In essence it translates low level byte arrays to structs/classes which are easier to work with in user code.

* Packet Reader
* Packet Parser
* Event Dispatcher
* Event Receiver
* Packet Generator
* Packet Writer