Week 7 - IoT with Raspberry Pi, SDN & Software-Defined IoT
50 MCQ Questions Based on Lecture Notes
1. IoT Remote Data Logging involves which three main operations?
a) Sense, Store, Display
b) Collect data from devices, send to server, control network remotely
c) Collect, Compress, Transmit
d) Read, Process, Delete
Answer: b)

2. In the Remote Data Logging system, the server port number used in the example is:
a) 8080
b) 12321
c) 10001
d) 2017
Answer: c)

3. In the Remote Data Logging client code, what type of socket is created?
a) TCP socket (SOCK_STREAM)
b) UDP socket (SOCK_DGRAM)
c) Raw socket
d) Unix socket
Answer: b)

4. In the Remote Data Logging server code, received data is saved in which file?
a) sensor_data.txt
b) DataLog.txt
c) output.txt
d) server_data.txt
Answer: b)

5. In the server code, the file is opened in which mode to save received data?
a) "w" (write mode)
b) "a" (append mode)
c) "r" (read mode)
d) "r+" (read-write mode)
Answer: b)

6. The client sends humidity and temperature data to the server as:
a) A JSON object
b) A string with values separated by comma: str(h)+','+str(t)
c) A binary format
d) An XML format
Answer: b)

7. In the server code, sock.recvfrom(4096) receives data with buffer size of:
a) 1024 bytes
b) 2048 bytes
c) 4096 bytes
d) 8192 bytes
Answer: c)

8. Socket programming creates which type of communication between nodes?
a) One-way communication
b) Two-way communication between server and client
c) Broadcast communication
d) Multicast communication
Answer: b)

9. In the IoT Remote Data Logging Part 3, data processing involves:
a) Only data storage
b) Data splitting/filtering and data plotting
c) Only data encryption
d) Only data compression
Answer: b)

10. Python's split() function splits a string based on:
a) Fixed character count
b) A specified separator/delimiter
c) Only spaces
d) Only commas
Answer: b)

11. MATPLOTLIB in Python is used for:
a) Machine learning
b) Plotting in 2D
c) Network programming
d) Image processing
Answer: b)

12. In MATPLOTLIB, which function adds a title to the plot?
a) header("title")
b) title("Simple Plot")
c) addTitle("title")
d) setTitle("title")
Answer: b)

13. In MATPLOTLIB, the ion() function:
a) Closes the current figure
b) Turns on the interactive mode
c) Creates a new figure
d) Adds subplot in a figure
Answer: b)

14. In the server plotting code, temperature is plotted in which color with which marker?
a) Blue color with circle marker
b) Red color ('r') with theta marker (
Θ
Θ)
c) Green color with square marker
d) Yellow color with cross marker
Answer: b)

15. In the current network, switches forward traffic in:
a) A centralized manner with global view
b) A distributed manner without global view of the network
c) A hierarchical manner
d) A ring-based manner
Answer: b)

16. SDN concept originated from which project at ACM SIGCOMM 2008?
a) SANE project
b) OpenFlow project
c) OpenDayLight project
d) Mininet project
Answer: b)

17. In which year did Stanford publish OpenFlow V1.0.0 specifications?
a) 2006
b) 2008
c) 2009
d) 2011
Answer: c)

18. Open Networking Foundation was formed in:
a) June 2009
b) October 2011
c) March 2011
d) 2008
Answer: c)

19. The basic concept of SDN is to:
a) Increase hardware complexity
b) Separate control logic from hardware switches and define control logic centrally
c) Distribute control among all switches
d) Replace all existing protocols
Answer: b)

20. Which of the following is NOT a component/attribute of SDN mentioned in the notes?
a) Hardware switches
b) Controller
c) Sensors
d) Flow-Rules
Answer: c)

21. TCAM in SDN rule placement stands for:
a) Total Content Addressable Memory
b) Ternary Content-Addressable Memory
c) Transfer Control Access Memory
d) Temporary Cache Accessible Memory
Answer: b)

22. TCAM is used in SDN switches because:
a) It is cheap and has large capacity
b) Fast processing is done using TCAM at the switches despite being cost-expensive
c) It supports all protocols
d) It has unlimited storage capacity
Answer: b)

23. When a switch receives a request with no matching flow-rule, it sends which message to controller?
a) FLOW-IN message
b) PACKET-IN message
c) REQUEST message
d) QUERY message
Answer: b)

24. Typically, how much delay is involved in a new rule placement in SDN?
a) 1-2 ms
b) 3-5 ms
c) 10-15 ms
d) 20-30 ms
Answer: b)

25. In SDN, Hard timeout means:
a) Rules are deleted when unused for a specific time
b) All rules are deleted from the switch at hard timeout
c) Rules are kept permanently
d) Rules expire after one use
Answer: b)

26. In SDN, Soft timeout means:
a) All rules are deleted at timeout
b) If no flow is received associated with a rule for a particular time, the rule is deleted
c) Rules are permanently stored
d) Rules are deleted after every request
Answer: b)

27. Which statement about SDN and OpenFlow is correct according to the notes?
a) SDN is OpenFlow
b) SDN is a technology/concept; OpenFlow is a protocol used for data-plane to control-plane communication
c) OpenFlow is more general than SDN
d) OpenFlow replaces SDN
Answer: b)

28. Which SDN switch software is described as the MOST popular one today?
a) Indigo
b) LINC
c) Open vSwitch
d) Pantou
Answer: c)

29. Pantou in SDN switches is used to:
a) Only create virtual networks
b) Turn a commercial wireless router/access point into an OpenFlow enabled switch
c) Only manage flow rules
d) Only provide security
Answer: b)

30. Southbound API in SDN is used for communication between:
a) Application layer and control layer
b) Control layer and infrastructure layer using OpenFlow protocol
c) Multiple controllers
d) End users and applications
Answer: b)

31. Northbound API in SDN is used for communication between:
a) Control layer and infrastructure layer
b) Control layer and application layer
c) Multiple controllers
d) Data plane and physical layer
Answer: b)

32. East-Westbound APIs in SDN are used for:
a) Communication between control and data plane
b) Communication among multiple controllers in the control layer
c) Communication between application and control layer
d) Communication between end devices
Answer: b)

33. Typically, a single-threaded SDN controller can handle how many requests per second?
a) 100 requests
b) 200 requests
c) 500 requests
d) 1000 requests
Answer: b)

34. In SDN, controllers are logically connected to switches in:
a) Multi-hop distance
b) One-hop distance (though physically in multi-hop distance)
c) Direct physical connection only
d) Wireless connection only
Answer: b)

35. If a controller is down in SDN, which solution is mentioned in the notes?
a) The network stops working
b) Backup controller that is a replica of the main controller takes over
c) The switches work independently
d) Traffic is automatically rerouted
Answer: b)

36. Mininet in SDN is used to:
a) Only test controller software
b) Create a virtual network with OpenFlow-enabled switches based on Python language
c) Only deploy physical switches
d) Only manage flow rules
Answer: b)

37. Which of the following is listed as a popular SDN controller configuration software?
a) Wireshark
b) OpenDayLight
c) Snort
d) Nmap
Answer: b)

38. Which benefit of integrating SDN in IoT is mentioned in the notes?
a) Increased hardware complexity
b) Simplified network management with visibility of network resources
c) Reduced device connectivity
d) Increased manual configuration
Answer: b)

39. Sensor OpenFlow (Luo et al.) introduced which type of data forwarding?
a) Protocol-centric and address-centric
b) Value-centric and ID-centric data forwarding
c) Only value-centric forwarding
d) Only ID-centric forwarding
Answer: b)

40. In Value-centric data forwarding in Sensor OpenFlow:
a) Data is forwarded based on the node ID
b) Sensed data is forwarded only if it exceeds a certain value
c) All data is always forwarded
d) Data is forwarded based on priority
Answer: b)

41. Soft-WSN (Bera et al.) provides which management feature for sensors?
a) Only topology management
b) Sensor Device Management, Delay management, Active-Sleep Management, and Topology Management
c) Only delay management
d) Only security management
Answer: b)

42. In Soft-WSN, delay management allows:
a) Fixed sensing delay
b) Delay for sensing to be changed dynamically in real-time
c) Only increasing delay
d) Only decreasing delay
Answer: b)

43. Experimental results of Soft-WSN show that compared to traditional WSN:
a) Packet delivery ratio decreases
b) Packet delivery ratio increases and replicated data packets are reduced
c) Both packet delivery and replicated packets increase
d) Network performance is the same
Answer: b)

44. In Soft-WSN, the number of control messages is higher than traditional WSN because:
a) It uses more sensors
b) Each time a node receives a new packet, it sends PACKET-IN message to controller for forwarding logic
c) It has more network nodes
d) It uses more complex protocols
Answer: b)

45. SDN-WISE (Galluccio et al., IEEE INFOCOM '15) designed:
a) Only a security framework for WSN
b) A software-defined WSN platform with flow-table for rule placement at sensor nodes
c) Only a routing protocol for WSN
d) Only an energy management system
Answer: b)

46. INPP in SDN-WISE protocol stack stands for:
a) Integrated Network Protocol Processing
b) In Network Packet Processing
c) Internal Node Packet Protocol
d) Intelligent Network Packet Protocol
Answer: b)

47. The SDN-WISE protocol stack is built above which standard at the physical/MAC layer?
a) WiFi (IEEE 802.11)
b) IEEE 802.15.4
c) Bluetooth (IEEE 802.15.1)
d) ZigBee
Answer: b)

48. In SDN-WISE, programming of sensor nodes can be done using:
a) Only C programming language
b) Any programming language through API
c) Only Python
d) Only Java
Answer: b)

49. A limitation of Sensor OpenFlow (Luo et al.) mentioned in the notes is:
a) It is too expensive
b) Real-life implementation of such method has NOT been done
c) It only works with specific hardware
d) It requires too much memory
Answer: b)

50. The key challenge of traditional WSN that SDN addresses according to the notes is:
a) Too many sensor nodes
b) Real-time programming of sensor nodes, vendor-specific architecture, and limited resources
c) Too much bandwidth usage
d) Too high power consumption only
Answer: b)

