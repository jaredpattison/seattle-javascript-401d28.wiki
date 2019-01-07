# Transmission Control Protocol
- Standards for establishing a network conversation
- Works with IP to send data packets
- It maintains open connections
- HTTP uses TCP
- TCP breaks messages into packets, sends them, confirms that they arrived, if not it asks for retransmission of them, once all are there it assembles them
- The reordering causes latency, so not best for streaming video or voice

