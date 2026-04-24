Week 2 - Connectivity Technologies & IoT Networking
50 MCQ Questions Based on Lecture Notes
1. 6LoWPAN stands for:
a) 6-Layer Low Power Area Networks
b) IPv6 over Low-power Wireless Personal Area Networks
c) Six Low Power Wide Area Networks
d) IPv6 Low Power Wide Area Protocol
Answer: b)

2. 6LoWPAN was created by which organization?
a) IEEE
b) ITU
c) Internet Engineering Task Force (IETF)
d) ISO
Answer: c)

3. Which RFC documents define 6LoWPAN according to the notes?
a) RFC 4919 and RFC 5933
b) RFC 1918 and RFC 2460
c) RFC 7252 and RFC 6690
d) RFC 3261 and RFC 4566
Answer: a)

4. 6LoWPAN allows IEEE 802.15.4 radios to carry which type of addresses?
a) 32-bit IPv4 addresses
b) 64-bit MAC addresses
c) 128-bit IPv6 addresses
d) 48-bit Ethernet addresses
Answer: c)

5. Which of the following is a use case of 6LoWPAN mentioned in the notes?
a) Only video streaming
b) IoT, Smart grid, and M2M applications
c) Only voice communication
d) Only industrial automation
Answer: b)

6. 6LoWPAN uses which addressing schemes?
a) Only 32-bit addresses
b) 64-bit Extended and 16-bit Short addresses
c) Only 128-bit addresses
d) Only 16-bit addresses
Answer: b)

7. 16-bit addresses in 6LoWPAN are:
a) Globally unique
b) PAN specific, assigned by PAN coordinator
c) Internet routable
d) Randomly assigned
Answer: b)

8. IPv6 multicast in 6LoWPAN is:
a) Fully supported
b) Not supported by 802.15.4, carried as link layer broadcast frames
c) Supported only in beacon mode
d) Supported only for routers
Answer: b)

9. In 6LoWPAN Dispatch Header, what do bits "0,1" identify?
a) The payload type
b) The Dispatch Type identifier
c) The source address
d) The hop count
Answer: b)

10. In the 6LoWPAN Mesh Addressing Header, what does the 'V' field indicate?
a) Version of the protocol
b) Whether originator uses 64-bit (V=0) or 16-bit (V=1) address
c) Whether the packet is valid
d) Voltage level of the device
Answer: b)

11. In the 6LoWPAN Mesh Addressing Header, "Hops Left" field is:
a) Incremented by each node before sending to next hop
b) Decremented by each node before sending to next hop
c) Set by the destination node
d) Fixed throughout transmission
Answer: b)

12. Which routing protocols are mentioned for use in 6LoWPAN?
a) OSPF and BGP
b) LOADng and RPL
c) RIP and EIGRP
d) IS-IS and OLSR
Answer: b)

13. LOADng routing protocol is derived from:
a) OSPF
b) AODV
c) BGP
d) RIP
Answer: b)

14. In LOADng, RREQ stands for:
a) Route Request
b) Router Requirement
c) Resource Request
d) Routing Requirement
Answer: a)

15. In LOADng, when a route is broken, which message is returned to the originator?
a) RREQ
b) RREP
c) RERR (Route Error)
d) RACK
Answer: c)

16. In LOADng, who is permitted to respond to an RREQ?
a) Any intermediate router with an active route
b) Only the destination
c) Any router in the network
d) Only the originator
Answer: b)

17. In LOADng, RREQ/RREP messages share a sequence number that is:
a) Randomly generated each time
b) Single unique, monotonically increasing sequence number
c) Decremented with each hop
d) Reset after each session
Answer: b)

18. RPL stands for:
a) Routing Protocol for Lossy networks
b) IPv6 Routing Protocol for Low-Power and Lossy Networks
c) Radio Protocol Layer
d) Reliable Packet Layer
Answer: b)

19. RPL maintains routing topology using:
a) Continuous broadcasting
b) Low rate beaconing
c) High frequency polling
d) Periodic flooding
Answer: b)

20. When RPL detects routing inconsistencies, the beaconing rate:
a) Decreases
b) Remains the same
c) Increases
d) Stops temporarily
Answer: c)

21. RPL routing optimization objectives include:
a) Only maximizing speed
b) Minimizing energy, minimizing latency, satisfying constraints
c) Only maximizing reliability
d) Only minimizing cost
Answer: b)

22. RPL operations require:
a) Unidirectional links
b) Bidirectional links
c) Only wired links
d) Only wireless links
Answer: b)

23. RFID stands for:
a) Radio Frequency Internet Device
b) Radio-Frequency Identification
c) Remote Frequency Identification
d) Radio Frequency Interface Device
Answer: b)

24. Compared to traditional barcodes, RFID tag data can be read:
a) Only within line-of-sight
b) Outside the line-of-sight
c) Only at close range
d) Only using optical readers
Answer: b)

25. An RFID tag consists of:
a) Only an antenna
b) An integrated circuit and an antenna
c) Only a microprocessor
d) A battery and antenna only
Answer: b)

26. Which type of RFID tags are most widely used?
a) Active tags
b) Passive tags
c) Semi-passive tags
d) Battery-assisted tags
Answer: b)

27. Passive RFID tags differ from active tags because:
a) They have more memory
b) They must be powered by a reader inductively before transmitting
c) They have longer range
d) They are more expensive
Answer: b)

28. AIDC in RFID context stands for:
a) Automatic Identification and Data Capture
b) Advanced Internet Data Communication
c) Automated Integration and Device Control
d) Automatic Information and Data Collection
Answer: a)

29. RFID uses which medium to perform AIDC functions?
a) Wired communication
b) Radio waves
c) Optical signals
d) Infrared signals
Answer: b)

30. Which of the following is an RFID application mentioned in the notes?
a) Only inventory management
b) Inventory management, asset tracking, personnel tracking, supply chain management
c) Only supply chain management
d) Only access control
Answer: b)

31. MQTT was introduced by which company in 1999?
a) Microsoft
b) IBM
c) Google
d) Amazon
Answer: b)

32. MQTT was standardized by OASIS in which year?
a) 2010
b) 2011
c) 2013
d) 2015
Answer: c)

33. MQTT is an ISO standard with number:
a) ISO/IEC 19464
b) ISO/IEC PRF 20922
c) ISO/IEC 30141
d) ISO/IEC 27001
Answer: b)

34. MQTT is based on which communication model?
a) Request-Response model
b) Publish-Subscribe model
c) Client-Server model
d) Peer-to-peer model
Answer: b)

35. In MQTT, the central communication point that dispatches messages is called:
a) Publisher
b) Subscriber
c) Broker
d) Router
Answer: c)

36. In MQTT, what is a "topic"?
a) A type of message encryption
b) A simple string used as routing information for the broker
c) A type of broker
d) A QoS level
Answer: b)

37. In MQTT topic hierarchy, the "+" wildcard represents:
a) Multilevel wildcard
b) Single level wildcard allowing arbitrary values for one hierarchy level
c) All topics
d) No wildcard
Answer: b)

38. In MQTT, the "#" wildcard allows subscription to:
a) Only one level
b) All underlying hierarchy levels (multilevel wildcard)
c) Only the top level
d) Only specific topics
Answer: b)

39. Which of the following uses MQTT according to the notes?
a) Only Amazon Web Services
b) Facebook Messenger, Amazon AWS, Microsoft Azure IoT Hub
c) Only Microsoft Azure
d) Only Facebook Messenger
Answer: b)

40. SMQTT is an extension of MQTT that uses:
a) Only TLS encryption
b) Lightweight attribute-based encryption with broadcast encryption feature
c) Only RSA encryption
d) Only AES encryption
Answer: b)

41. The four main stages of SMQTT algorithm are:
a) Connect, Publish, Subscribe, Disconnect
b) Setup, Encryption, Publish, Decryption
c) Register, Encrypt, Send, Receive
d) Initialize, Encode, Transfer, Decode
Answer: b)

42. CoAP stands for:
a) Connected Application Protocol
b) Constrained Application Protocol
c) Cloud Application Protocol
d) Core Application Protocol
Answer: b)

43. CoAP is built over which transport protocol?
a) TCP
b) UDP
c) SCTP
d) DCCP
Answer: b)

44. CoAP architecture is divided into which two main sub-layers?
a) Physical and Data Link
b) Messaging and Request/Response
c) Network and Transport
d) Application and Session
Answer: b)

45. Which of the following is NOT a CoAP messaging mode?
a) Confirmable
b) Non-confirmable
c) Persistent
d) Piggyback
Answer: c)

46. In CoAP, Piggyback mode is used when:
a) Server response comes separately from acknowledgment
b) Server sends response directly within the acknowledgment message
c) No acknowledgment is required
d) Multiple responses are expected
Answer: b)

47. XMPP stands for:
a) Extended Mobile Protocol
b) Extensible Messaging and Presence Protocol
c) Extra Message Passing Protocol
d) Extended Machine Protocol
Answer: b)

48. XMPP is based on which markup language?
a) HTML
b) XML
c) JSON
d) YAML
Answer: b)

49. A weakness of XMPP mentioned in the notes is:
a) It is not open standard
b) Does not support QoS and text-based communication induces higher network overheads
c) It requires central server
d) It does not support encryption
Answer: b)

50. AMQP message delivery guarantee "Exactly-once" means:
a) Message delivered at most once
b) Message will always certainly arrive and do so only once
c) Message delivered at least once
d) Message may not be delivered
Answer: b)