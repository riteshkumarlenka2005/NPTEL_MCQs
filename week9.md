Week 9 - Cloud Practical, Sensor-Cloud & Fog Computing
50 MCQ Questions Based on Lecture Notes
1. OpenStack was launched as a joint project between which two organizations?
a) IBM and Google
b) Rackspace Hosting and NASA
c) Amazon and Microsoft
d) Cisco and Dell
Answer: b)

2. OpenStack was launched in which year?
a) 2008
b) 2010
c) 2012
d) 2014
Answer: b)

3. Which of the following is the latest OpenStack version mentioned in the notes?
a) Newton
b) Liberty
c) Ocata
d) Mitaka
Answer: c)

4. OpenStack Keystone is the:
a) Dashboard service
b) Identity service providing authentication and authorization
c) Compute service
d) Networking service
Answer: b)

5. OpenStack Horizon is the:
a) Object storage service
b) Dashboard/GUI of the software providing overview of other components
c) Block storage service
d) Identity service
Answer: b)

6. OpenStack Nova is the:
a) Image service
b) Compute service where instances are launched
c) Networking service
d) Object storage service
Answer: b)

7. OpenStack Glance is used for:
a) Block storage
b) Image service - discovering, registering, retrieving VMs and snapshots
c) Networking service
d) Billing service
Answer: b)

8. OpenStack Swift provides:
a) Compute resources
b) Object storage to store data safely, cheaply and efficiently
c) Networking services
d) Block storage
Answer: b)

9. OpenStack Neutron provides:
a) Compute resources
b) Networking service enabling other services to communicate and allowing custom networks
c) Block storage
d) Object storage
Answer: b)

10. OpenStack Ceilometer is used for:
a) Block storage management
b) Billing - tracking what service is used and how long
c) Network management
d) Image management
Answer: b)

11. To install OpenStack using Devstack, which command clones the Devstack repository?
a) sudo apt-get install devstack
b) git clone https://git.openstack.org/openstack-dev/devstack
c) pip install devstack
d) wget devstack.org/install
Answer: b)

12. In Devstack installation, the local.conf file contains:
a) Only network configuration
b) Admin password, Database password, Rabbit password, Service password, and Host IP
c) Only security settings
d) Only compute settings
Answer: b)

13. To run the Devstack installation, which script is executed?
a) install.sh
b) stack.sh
c) setup.sh
d) deploy.sh
Answer: b)

14. Sensor-Cloud is defined as:
a) Simply dumping sensor data into cloud
b) More than integration of sensors and cloud - it involves virtualization of sensor nodes with pay-per-use
c) Only cloud storage of sensor data
d) Only wireless sensor network management
Answer: b)

15. In Sensor-Cloud, the concept of virtualization means:
a) One sensor appears as a different type
b) One sensor node/network appears as many
c) Multiple sensors merge into one
d) Sensors are replaced by virtual software
Answer: b)

16. In WSN vs Sensor-Cloud, who is responsible for redeployment in Sensor-Cloud?
a) WSN-user
b) SCSP (Sensor-Cloud Service Provider)
c) End-user
d) Sensor-owner
Answer: b)

17. The three main actors in Sensor-Cloud are:
a) Users, Administrators, and Developers
b) End-users, Sensor-owners, and SCSP (Sensor-Cloud Service Provider)
c) Providers, Consumers, and Regulators
d) Sensors, Gateways, and Servers
Answer: b)

18. SCSP stands for in Sensor-Cloud context:
a) Sensor Computing Service Platform
b) Sensor-Cloud Service Provider
c) Sensor Control Service Protocol
d) Sensor Cloud Storage Platform
Answer: b)

19. End-users in Sensor-Cloud are:
a) Aware of which physical sensor is allocated to them
b) Unknown about what and which physical sensor is/are allocated to serve the application
c) Responsible for sensor deployment
d) Responsible for sensor maintenance
Answer: b)

20. Sensor-owner in Sensor-Cloud:
a) Uses sensors for personal applications only
b) Purchases physical sensor devices, deploys over different geographical locations, and lends to sensor-cloud
c) Only maintains the cloud infrastructure
d) Only manages end-user applications
Answer: b)

21. In Sensor-Cloud, Sensor-as-a-Service is abbreviated as:
a) SaaS
b) Se-aaS
c) SenS
d) SeS
Answer: b)

22. CoV-I in Virtual Sensor composition refers to:
a) Formation of Virtual Sensor Group across multiple regions
b) Optimal formation of Virtual Sensor using homogeneous sensor nodes within same geographical boundary
c) Composition of heterogeneous sensors
d) Cross-region virtual sensor management
Answer: b)

23. CoV-II in Virtual Sensor composition refers to:
a) Single region sensor composition
b) Formation of Virtual Sensor Group using heterogeneous physical sensor nodes across different geographical locations
c) Only homogeneous sensor composition
d) Only local sensor management
Answer: b)

24. Why is Data Caching needed in Sensor-Cloud?
a) To increase data generation rate
b) Because environmental conditions change slowly, unnecessary sensing causes energy consumption
c) To increase bandwidth usage
d) To increase sensor deployment
Answer: b)

25. In Sensor-Cloud caching, Internal Cache (IC) is responsible for:
a) Re-caching data from physical sensors
b) Handling requests from end-users and deciding whether to provide data directly or re-cache from external cache
c) Only storing data permanently
d) Only transmitting data to cloud
Answer: b)

26. In Sensor-Cloud pricing, the two components of the proposed pricing scheme are:
a) Hardware cost and software cost
b) Pricing attributed to hardware (pH) and Pricing attributed to Infrastructure (pI)
c) Fixed cost and variable cost
d) Deployment cost and maintenance cost
Answer: b)

27. The goal of the Dynamic Optimal Pricing scheme in Sensor-Cloud includes:
a) Only maximizing SCSP profit
b) Maximizing profit of SCSP, maximizing profit of sensor owner, and end users' satisfaction
c) Only minimizing cost for end users
d) Only maximizing sensor owner profit
Answer: b)

28. The term "Fog Computing" was coined by:
a) IBM
b) CISCO
c) Amazon
d) Google
Answer: b)

29. The primary aim of Fog Computing is to:
a) Replace cloud computing entirely
b) Extend the cloud nearer to IoT devices and solve problems faced by cloud during IoT data processing
c) Only provide additional storage
d) Only provide security
Answer: b)

30. Fog Computing acts as:
a) A replacement for cloud
b) An intermediate layer between cloud and devices
c) Only a networking layer
d) Only a storage layer
Answer: b)

31. According to the notes, what percentage of world's data will come from sensors alone by 2020?
a) 20%
b) 40%
c) 60%
d) 80%
Answer: b)

32. How much data is generated per day according to the notes?
a) 1.5 quintillion bytes
b) 2.5 quintillion bytes
c) 3.5 quintillion bytes
d) 4.5 quintillion bytes
Answer: b)

33. The three main issues with current cloud model that make Fog Computing necessary are:
a) Cost, Security, and Privacy
b) Volume, Latency, and Bandwidth
c) Speed, Storage, and Processing
d) Reliability, Scalability, and Security
Answer: b)

34. Latency in cloud computing context is defined as:
a) The speed of data processing
b) The time taken by a data packet for a round trip
c) The bandwidth of the network
d) The storage capacity of the cloud
Answer: b)

35. In Fog Computing, the total latency when sending time-sensitive data to cloud is:
a) Only transmission time
b) T(device to cloud) + T(data analysis) + T(cloud to device)
c) Only analysis time
d) Only processing time
Answer: b)

36. According to the notes, how many connected vehicles will be worldwide by 2020?
a) 100 million
b) 250 million
c) 500 million
d) 1 billion
Answer: b)

37. Data in IoT is classified into how many types based on sensitivity for Fog processing?
a) Two types
b) Three types (very time-sensitive, less time-sensitive, not time-sensitive)
c) Four types
d) Five types
Answer: b)

38. Non-time-sensitive data in Fog Computing is:
a) Analyzed at the nearest fog node
b) Sent to cloud for storage and future analysis (can wait hours, days, weeks)
c) Analyzed at the aggregate fog node
d) Discarded after collection
Answer: b)

39. Less time-sensitive data in Fog Computing is:
a) Analyzed at the nearest fog node immediately
b) Sent to the aggregate node for analysis (analyzable after seconds or minutes)
c) Sent directly to the cloud
d) Discarded
Answer: b)

40. Most time-sensitive data in Fog Computing is:
a) Sent to the cloud for analysis
b) Analyzed at the nearest fog node within fraction of a second
c) Sent to the aggregate node
d) Stored for later analysis
Answer: b)

41. Fog nodes can be which of the following devices according to the notes?
a) Only specialized fog hardware
b) Routers, embedded servers, switches, video surveillance cameras, etc.
c) Only servers
d) Only routers
Answer: b)

42. The three characteristics required for a fog node are:
a) Speed, Size, and Cost
b) Storage, Computing facility, and Network connectivity
c) Power, Security, and Speed
d) Reliability, Cost, and Performance
Answer: b)

43. In the Fog Computing hierarchy, the geographical coverage of fog nodes closest to devices is:
a) Global coverage
b) Very local coverage
c) Wider coverage
d) Continental coverage
Answer: b)

44. IoT data storage duration at fog nodes closest to devices is:
a) Months to years
b) Transient (very short)
c) Hours to days
d) Weeks to months
Answer: b)

45. Analysis duration at fog aggregate nodes is:
a) Fraction of a second
b) Seconds to minutes
c) Hours to weeks
d) Days to months
Answer: b)

46. Which of the following is an advantage of Fog Computing related to privacy?
a) All data is sent to cloud
b) Every industry can analyze data locally and store confidential data in local servers
c) No data privacy is maintained
d) Only cloud-based privacy
Answer: b)

47. Fog Computing supports mobility because:
a) Fog nodes are always fixed
b) Nodes can be mobile and can join and leave the network anytime
c) Only cloud nodes can be mobile
d) Only end devices can be mobile
Answer: b)

48. Real-time health analysis using Fog Computing benefits:
a) Only hospital administration
b) Patients with chronic illness through real-time monitoring and immediate emergency alerts
c) Only healthcare providers
d) Only insurance companies
Answer: b)

49. Real-time rail monitoring using Fog Computing is important because:
a) Railway data is not time-sensitive
b) For high-speed trains, sending data to cloud for analysis is inefficient due to latency
c) Cloud is adequate for rail monitoring
d) Rail data is too small for fog
Answer: b)

50. A challenge of Fog Computing related to programming architecture is:
a) Too many programming languages available
b) Fog nodes may be mobile and many data processing frameworks are statically configured, unable to provide proper scalability and flexibility
c) Too few programming tools
d) No programming standards exist
Answer: b)