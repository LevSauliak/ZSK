## TEST 1
# Introduction to networks with QoS

## Trends
1. faster media
2. more traffic
3. traffic > capacity
4. data > voice
5. quality of service
6. each over IP
7. distinction instead of the integration
8. MPLS implementation (MultiProtocol Label Switching - a routing technique used in networks to direct data traffic based on labels rather than network addresses)
9. traffic engineering (optimization of the performance and the quality for network users)
10. mobility (radio, cellular, mobile devices), information security, information flood

## The fibre networks
WDM - Wavelength Division Multiplexing.
- Uses a multiplexer and the transmitter to joint the several signals together and a demultiplexer at the receiver to split them apart, at the same time.

CWDM - Coarse Wave Division Multiplexing
- 18 optical channels, big distance between channels (20 nm)
- low cost solution (transmitters and the opctic fiber)

DWDM - Dense Wavelength Division Multiplexing
- To severel dozen waves - 40 channels with interval 100 GHz or 80 channels with 50 GHz interval.
- Standard distance between channels: 0.8 (0.4) nm

UDWDM - Upltra Dense Wavelength Division Multiplexing
- to several hundred channels
- distance between channels: 0.1 nm
- running at: 40 Gbps or even 100 Gpbs on each channel

### Terms
- dispersion - stretching a light pulse in time during propagation in an opctical fiber because different signal components propagate at different speeds. Limits transmission distance at a given speed.
- Raman amplification - amplyfying an optical signal directly in an optical fiber using the phenomenon of Stimulated Raman Scattering (SRS).
- OADM - Optical Add/Drop Multiplexer

#### Bands
- C-band - the gold standard
- L-band - C-band extension for increased throughput
- O-band - used in 1 Gpbs and 10 Gpbs Ethernet, low dispersion but higher attenuation
- E(Extended)/S(Short Wavelength)/U (Ultra-long) - less popular, rather complementary or experimental

## The wireless networks
Wifi 1 - 8.
Frequency increase, security improvement, efficiency improvement.

## Problems with DiffServ
- Packets handling is described for each stage (in each router) separately
- Designed for static SLA
- DiffServ is unidirectional (receiver has no control)
- QoS is for the aggregated, not individual microflows
- Alone DiffServ is not enough in the backbone network
- Signalization is needed by means of RSVP

# Multimedia communication in the IP networks
Quality of service - networks shall guarantee application the performance level needed to operate for this application.

## Network application with the quality of service
### Multimedia application classes
1. Streaming sending of stored audio and video files
2. Streaming sending of stored audio and video in the broadcasting live mode
3. Interactive audio and video in the real time

### Basic characteristics
- Generally vulnerable to delays
- Resistant for losses (cause only small disruptions)

## Requirements for multimediia
Low **Jitter** - (out of synchronization) - is the delay variablity of the packet in the single packet stream.
Delay: low <150ms
Loss: headers must be preserved

## Streaming sending
Constantly transmitting rest part of the media while it's being played.
- media stored in the source
- transmitted to the client
- streaming sending: playing at client begins before receiving of all data

## TCP/UDP/IP - best effort services.
- lack of guarantee for delay, loss of data
- today's internet multimedia appliccation use techniques from application layer to reduce effects of delays, loss of data

## Streaming sending from Streaming server
1. Web browser receives meta file
2. Web browser initiates media player, transmit meta file
3. media player contact the streaming/web server
4. streaming
- Another than HTTP protocol between Web Server and Media Player is allowed by this architecture
- It can use UDP instead of TCP

## UDP or TCP
### UDP
- Server sends with the right speed for the client (regardless of the network overload)
- A short delay of playback offsetting variablity of the network delay
- Bug fixing: as the time allows

### TCP
- Sending with maximum psosible speed in TCP
- Rate of fulfilment is fluctuated depending on the overload control of tcp
- Bigger delay of playout: the proper TCP feed-rate
- HTTP/TCP more easily goes through the firewalls

## Control of media streaming sending by the client: RTSP
### HTTP
- Does not dieal with the content of media.
- Lack of commands for rewind, fast-forward, etc.

### RTSP ( Real Time Streaming Protocol): RFC 2326
- Client-server protocol of the application layer
- To control the playout by the user: rewind back, rewin fast forward, pause, replaying, changing of positioning, etc.

**WHAT IT DOESN'T DO:**
- Doesn't specify how media is coded, compressed and encapsulated (Which can be specified in RTP or other protocols)
- Doesn't limit the way of the transmission streaming media: can use both UDP or TCP.
- Doesn't specify in what way player is buffering the audio/video

### RTSP: control out of band
- Channels "out of band" and "within band" use different port numbers.
- RTSP, as FTP uses two ports: signaling messages of RTSP use another port numbers then media streaming. 554
- Media streaming is treated as **within band**.

# Protocols for the real-time interactive applications
## Real Time Protocol (RTP)
- RTP describes the structure of packets for packets that carry data about audio and video
- RTP packets provide:
  - Identification of payload type
  - Sequence number for packets
  - Time stamp
- RTP is used in the terminal systems
- RTP packets are embedded in UDP segments
- Compatibility: if two applications of the internet telephone use the standard protocol (RTP), they can cooperate.

## RTP uses UDP
- RTP libraries provides interface of the transport layer that extends UDP:
  - port numbers, IP, addresses
  - identification of payload type
  - numbering of packet sequence
  - time stamping

## RTP and QoS
- RTP **does not** provide any mechanisms that guarantees delivering data on time and other guarantees for quality of service.
- RTP headers are visible in terminal systems, intermediate routers don't see them.

## Real Time Control Protocol (RTCP)
- Works including RTP
- Each member RTP session periodically transmits RTCP control packets to all participants.
- EAch RTCP packet contains sender report and/or recipient report.
- The statistic shall contain number of sent and lost packets, delay variablity, etc.

```markdown
#notes

RTSP, RTP and RTCP may work together.
RTSP controls the session (play, pause, teardown)
RTP carries the audio/video media from streaming server to player
RTCP monitors quality and gives statistic, which can be used to improve the quality of service.

```

## Session Initiation Protocol (SIP)
**Does not carry voice or video.**
The real media is carried by RTP and monitored by RTCP. SIP substituse RTSP.

Used for:
- VoIP phone calls
- Video calls
- Instant messaging sessions
- Online meeting applications

SIP job is to:
1. Locate the user
2. Set up the call
3. Manage the session (adding new media stream, changing coding, other people invintation)
4. Terminate the call

## Name Translation and user location
Caller wants to make connection with recipient, but he only has name or e-mail of recipient.
Result can be based on: time of day, caller, status of recipient, etc.

Services provided by SIP servers:
- registrar
- proxy server

## QoS Rules of Guarantees
### Classification
Marking the packet, so that router nows the difference between individual classes, and can prioritize important packets.
### Isolation
Provide security (isolation) - protect one class against another.
### Admission control
Connection admission: flow declares its needs, network can block the connection if could not meet the requirements.
### Performance
Providing isolation and controlling access, resources shall be used as efficiently as possible.

## Mechanisms of scheduling and control
### Scehduling
Take the next packet to send through the link
### Scheduling FIFO
Send in the order in which queue was created
- Strategy of deleting:
    if packet comes into full queue, we can drop tail (loose incoming packet), delete based on priority, or loose randomly.
### Scheduling of priorities
Packet transmission with the highest priority in queue.
### Cyclic scheduling
- a lot of classes
- cyclic scanning the queues of classes, handling one queue from each class
### Weighted Fair Queuing (WFQ)
- Generalized periodicity
- Each class gets weighted quantity of service in each cycle.

### Token Bucket
Reduce entry to a defined size of bundle and average speed.
- Bucket may contain b tokens.
- Tokens are generated with speed r tokens/sec, unless bucket is full
- Over amount of time with t: number of permitted packets are less than or equal to `rt+b`

# Introduction to the computer network management

Network management covers implementing, integration and coordination hardware, software and human resources in order to monitor, test, query, configure, analyze, evaluaate and confrol network resources in order to implement real time requirements, performance, and QoS at acceptable cost.

## ECAPS
Falut management
Configuration management
Accounting management
Performance management
Security  management

### Fault management
Function for Customer Relationship Management (CRM)
- Registration of failures, trouble tickets
- Receiving reports on faults
- Alerts correlation, diagnostic testing
- Identification and diagnosis of faults
- Maintenance operations
- Avoiding faults with soft configuration

### Configuration management
- Maintaining the information on the network configuration and its components
- Identification of the status and the location of devices
- Initializations, configuration and switching off of devices
- Enabling long-term connections

### Accounting management
- Collecting information about the use of services
- Linking the info with the services tariffs (issuing invoices)
- Monitoring of the additional user's options
- Analysis of the information for marketing

### Performance Management
Functions of Traffic Engineering and Capacity planning (Extended Resource Planning)
- Collecting of information about the network traffic
- Use of information about the network traffic for the planning of the network resources development
- Monitoring the levele of the resource utilizatioon and response times
- Identification of bottlenecks and congestions, stopping them with software configurations (Relationship with configuration management)
- Service quality monitoring for services with concluded quality agreements

### Security management
- Authentication: verifying the users and applacations identity
- Access control to the network resources, systems, services and network management systems
- Confidentiality: encryption of confidential information
- Integrity: safeguarding the information from modification
- Analysis of the network use for intrusion detection
- Possibility of the audit for the network security
- Collecting of information needed for digital forensics

## ITU "X" standards
International Telecommunications Union

X.1 - X.199 - different standards of networks and communication
X.200 OSI(Open Systems Interconnection) model
X.300 Internetworks
X.400 Electronic mail (e-mail)
X.500 Directory services - LDAP (Lightweight Directory Access Protocol)
X.700 OSI Management (TMN) - SNMP (Simple Network Management Protocol)

## Telecommunications Management Network (TMN)
- TMN enables to combine management systems with different communication and information devices:
  - defines the interfaces of the management systems and devices
  - devices are modelled using the object-modelling techniques
  - interfaces allow conntrolling devices
  - has multi-layered architecture

Uses the object model in order to simplify the management
- Objects are hiding the details of the presented devices
- objects define the communication interface with a device
- not all objects are physical devices

Database for TMN
- Management Information Base (MIB)
- Object-oriented, distributed database
- Each TMN agent shall update its part of MIB
-
TMN has its IDL (Interface Definition Language)
Operation on objects:
- GET, SET (on the attributes of the object)
- ACTION, CREATE, DELETE (relates to the object)
- NOTIFICATION (alarm notification sent by the object)

# Ip network management
## Simple Network Management Protocol (SNMP)
- SNMP manager collects data and processes it, using Network Management Application (NMA)
- Agents are the data warehouses with objects that are defined in multiple database Management Information Bases(MIB)
- Work on manager-agent model
- SNMP is used for communication between Manager and Agent
- Uses UDP (connectionless)

Two types of communication in protocol:
request response(synchronic) and messages about events(asynchronic)

SNMPv2c encapsulates messages of SNMPv2 protocol in the messages of SNMPv1 protocol

SNMPv3
- Adds the functions for the information security: confidentiality, integrity
- Adds better authentication (username and password) instead of "community"
- Adds the feature called access control by means of views

## 4 main components:
- Structure of Management Information (SMI)
  Data definition language for objects in MIB database
- Management Information Base (MIB)
  Distributed database of information for network management
- SNMP protocol
  Communicates information, commands between the management and the managed objects
- Security, administration

## MIB and their categories
MIB defines variables available in the managed device
Defines according to the SMI rules
Each managed object has the identifier

- MIB 1:
  - 114 standard objects
  - included objects are necessary either to the configuration management or to the accident management or to the accident management or to the accident management
- MIB 2:
  - Extends MIB 1
  - 185 defined objects

## Identifiers in SNMP
Hierarchical object naming
Each node has name and number

`1.3.6.1.2.1.7.1`
1 - ISO
3 - ISO-ident. Org.
6 - US DoD (Department of Defense)
1 - Internet
2 - management
1 - MIB2
7 - UDP
1 - udpInDatagrams

## Remote MONitoring (RMON)
- RMON is MIB database
- RMON collects information for the entire subnet
- RMON 1 includes the data linked layer
- RMON 2 applies to all higher layers

## SNMP against CMIP (TMN)
Polling and events. Low complexity. variables, no inheritance.

## Abstract Syntax notation 1 (ASN.1)
- Standard ISO X.680 - Widely used in Internet
- BER: Basic Encoding Rules
  - Describes in which way objects defined in ASN.1 should communicate

## TLV Coding
T: type
L: length
V: value

## Protection of information in SNMPv3
- encryption: DES or AES encrypts SNMP message
- authentication: calculate, send Message Integrity Check: MIC(m,k), value m, secret key k
- protection against attack with repetition (one time result identifier)
- access control by views: SNMP unit maintains a database with access rights and policies for users. This database is also an object

## Security in SNMP
SNMPv1: community authentication
SNMPv3: user and password, md5 or sha, encryption

# Protocols of the directory services
Directory service is a structured repository of information about the people and resources of the organization, a database with access to the network.
Directory service implements and allows to control access rights to itself and other resources and services

## DNS
Domain Name System is an example of the directory services:
- hierarchical structure
- for each record is created a unique key and the groups of attributes (Ip address, post office server, etc)

## NIS/NIS+
Network Information Service, also known as Yellow Pages

## X.500
Uses OSI protocol stack
Hard service: very complex, detailed, and expensive to implement

## **LDAP** (Lightweight Directory Access Protocol)
Lightweight implementation of X.500
Uses TCP (but can use other protocols)
90% of X.500 functionality
10% of its costs

Can use simple passwords or Kerberos, public keys.

# Active Directory
Implementation of directory service for Windows systems created by Microsoft
Implements LDAP protocol

extends functionality of LDAP with:
- Group policy
- Trust management
- Software distribution

NTDS (New Technology Directory Services) - store information about predefined objects (users, computers, groups)

## Active Directory Domain Services
- Introduces the hierarchical structure of the information storage
- Able to extend the schema

AD LDS (Active Directory Lightweight Directory Services) - a lightweight and independent substitute of AD

## Components of AD
- DS (Domain Services) - central database
- RMS (Right management Service) - allows to control documents
- FS (Federation Services) - ability to use the identity verification and access rights in and outside of windows environment (SSO)
- CS (Certificate Services) - certification center
- LDS (Lightweight Directory Services) - substitute of AD for application

### Types of items
leaf - a terminal element
container - an element that contains other elements

Hierarchy:
- forest
- tree (share single DNS)
- root
- organization unit
- leaf

## Trust Relationships
Main features of AD:
- authentication of objects: users, computers
- authorization of access to object
- domains connected by the relationship either trust each other (bilateral) or one trusts the other (single sided)
- domains within a single forest (or same tree) trust each other

# Introduction to the mobile networks
Provides Network, Data link and Physical layers of the OSI model.

## Frequencies for mobile communications
- VHF - UHF for mobile radio (reliable connections)
- SHF and higher for directed radio links, satellite communication (big bandwidth)
- WLANs use frequency from UHF to SHF (some system planned in EHF), limited due to wave absorption by water and oxygen

## Signals
### I
Physical representation of information
classification:
- continuous time / discrete time
- continuous-valued / discrete valued
- analog signal = continuous-time and continuous-valued
- digital signal = discrete-time and discrete-valued

### II
Different representations of signals:
- amplitude
- frequency
- phase diagram

## Antennas
- Reception of electromagnetic waves, combining cable and wireless transmission
- Real antenna has directional effects (vertical and/or horizontal)
- Radiation pattern: measurement of radiation around the antenna

The length of the antenna is proportional to wavelength `length/2` (Hertz dipole)

## Directional and sector antennas
used in microwave communication or in GMS's base stations

## Signal propagation
### Ranges
- transmission range: communication is possible in both directions, low error rate
- detection range: detection of the single is possible, communication is not (too high error rate)
- interference range: signal may not be detected, adds to the background noise and may interfere other transmissions

### Environment
Propagation in free space like light
Receiving power declines proportional to 1/(d^2) in vacuum
Receiving power in real environments additionally affected by:
atmosphere, weather conditions, shadowing (obstacle), reflection at large obstacles, refraction, diffraction at edges

### Path
Signal can take many different paths between sender and receiver arriving at different times with different signal strength at the receiver due to reflection, scattering, diffraction

Interference with "neighbor" symbols: **Inter Symbor Interference** (ISI)

## Multiplexing
Multiplexing is done in 4 dimensions (parameters):
- space (s)
- time (t)
- frequency (f)
- code (c)

Goal: multiple use of shared medium

## Frequency Division Multiplexing (FDM)
Separation of the whole available spectrum into smaller frequency bands
- A channel gets a certain band for the spectrum exclusively for the whole time of the communication
not complex, but inflexible, wastes bandwidth if channels aren't used permanently

## Time Division Multiplexing
A channel gets the whole frequency spectrum for a certain amount of time
High throughput but requires precise clock synchronization

## Combination of both ^
Example: GSM (Global System for Mobile Communications) - communication with base station
Better protection against tapping and frequency and time selective interference, higher bandwiidth in comparison with code division multiplexing
but needs complex coordination between sender and receiver

## Code Division Multiplexing
Each channel has a unique code
- All channels use the same spectrum at the same time
- Efficient Use of bandwidth, no need for synchronization, good protection
- lower data rates for user, requires decoding in the receiver

## Modulation
- Digital modulation (ASK, FSK, PSK) - digital data is translated into an analogue signal (baseband)
- Analog modulation - shift centre frequency of baseband signal up to the radio carrier

Goals:
- smaller antennas
- FDM (Frequency Division Multiplexing)

Methods:
- Amplitude Modulation
- Frequency Modulation
- Phase Modulation

### Digital Modulation
Modulation of the digital signals called Shift Keying

- Amplitude Shift Keying (ASK):
  - very simple, low bandwidth requirements
  - susceptible for interference
- Frequency Shift Keying (FSK):
  - needs larger bandwidth
  - more robust against interference
- Phase Shift Keying (PSK):
  - complex
  - robust against interference

## Spread Spectrum technology
Interference depends on frequency and signals can interference in the narrow bandwitdth
Solution: spread the narrow band signal into a broad band signal by means of special code

### DSSS (Direct Sequence Spread Spectrum)
XOR of the signal with the random number (like of encoding)
- reduces the damping frequency
- in mobile network mobile station can use the same band, many base stations can detect and pick up the signal, soft handover
- requires a precise power control

### FHHS (Frequency Hopping Spread Spectrum)
Has fast (several frequencies per one user bit) and slow hopping (several user bits per frequency)
- Distortion and suppression of frequency are limited to a short period of time, simple impnementation, uses small portion of frequency
- Not robust, simpler to detect

## Cellular Structure
- Implements space multiplexing: base station supports a certain area (cell)
- Mobile devices communicate via the base stations

- Problems:
  - wired network needed to connect base stations
  - need of handover (change of the user from one station to another)
  - interference with other cells
- Sizes of the cells: ~100 m in towns, up to 35km in the countryside

## Frequency planning
Reuse of frequency only at a a sufficient distance between base stations

- Fixed frequency assignment:
  - some frequencies are assigned to certain cells
  - problem: various traffic load in different cells
- Dynamic frequency assignment:
  - base station selects the frequency depending on the frequency used by the adjacent cells
  - dynamic traffic (more resources to the cells that need it)

## Cell breathing
- In CDMA (code division multiple access, that uses spread spectrum) based systems geographic size of cell service area depndes on the traffic load
- Additional traffic disruption to other users
- When the load is too large, users go beyond the cells

## TEST 2
# Multi access protocols

## Near and far stations
- Station A and B send, C receives
  - signal strength decreases proportional to the square of the distance
  - signal of sender A may be drowned by signal of B
  - signal C cannot receive A

- if C is used for medium access control, B will block out terminal A completely
- precise power control of sender is needed

## Access Methods: SDMA/FDMA/TDMA
SDMA (Space Division Multiple Access):
  - dividing space into sectors, use of the directional horn antennas
  - cell structure

FDMA (Frequency Division Multiple Access):
  - assign a certain frequency to transmission channel
  - permanent, slowly variable, fast variable

TDMA (Time Division Multiple Access):
  - channel obtained a certain frequency for a certain amount of time

## DAMA - Demand Assigned Multiple Access
- Reservation may increase performance to 80%
  - sender reserves the future time slot
  - broadcasting in this slot is possible without collision
  - reservation may cause high latency
  - typical approach for satellite links

## MACA - Collision Avoidance
- Multiple Access with Collision Avoidance uses a two-step signaling procedure to address the hidden and exposed terminal problems:
  - RTS (Request to Send): a sender requests the right to send from a receiver with a short RTS packet before it sends a data packet
  - CTS (Clear To Send): the receiver grants the right to send as soon as it ready to receive

## Examples for MACA
- MACA avoids the problem of hidden terminals:
  - A and C want to send to B
  - A first sends RTS
  - C waits after CTS from B
- MACA avoids the problem visible terminals:
  - B wants to send to A, C to another terminal
  - now C does not need to wait because it does not receive CTS FROM A

## CDMA (Code Division Multiple Access):
  - all terminals transmit on the same frequency probably at the same time and can use the entire bandwidth of the channel.
  - each sender has a unique, random number, and calculates XOR of this signal with this number
  - receiver can "tune" to signal if it know the number, tuning is done by the correlation function

Disadvantages:
  - greater complexity of the customer
  - all the signals should have the same power in the recipient

Advantages:
  - all the terminals use the same frequency
  - the large space codes compared to the frequency
  - the distortion are not encoded
  - easy to use encryption and redundant code

## Comparison of SDMA/TDMA/FDMA/CDMA
| method | sdma | tdma | fdma | cdma |
|--------|------|------|------|------|
| idea | division of space into cells, clusters | division of time on disjoing slots | division of the  frequency band on disjoint smaller bandwidth | division using orthogonal codes |
| terminals | only one terminal can transmit in one cell/cluster | all terminals are active in short time slots in the same frequency | each terminal has its own frequency for the all time | all terminals can transmit in the same place, in the same time and in the same frequency |
| separation of signals | cell structure, directional antennas | synchronization in time | filtering by the frequency | code and the special receiver |
| advantages | very simple, increases the number of users per km^2 | known, fully digital, flexible | simple, known, resistant | flexible, uses less frequency, soft handover |
| disadvantages | not flexible, antennas are usually stationary | needs guard spaces, hard synchronization | not flexible, frequencies a rare resource | need for complex power control of the sender |
| info | useful only in conjuction with TDMA, FDMA or CDMA |  standard in cable network, used with FDMA/SDMA in many mobile networks | usually combined with TDMA and SDMA | there are still problems, greater complexity, the less you expect integrated with TDMA/FDMA |

# GSM - Global System for Mobile communications
Uses Space multiplexing.
Database that support GSM communication: Home Location Register is larger than Visitor Location Register.

## Serivces provide by GSM
Telecmmunication services:
- telephony
- emergenecy numbers
- SMS: short messages service (to 160 bytes)
- voice mail
- fax group 3
- email
- MMS - Multimedia Messaging Services
- RCS - Rich Communication Service (up to 105 MB)

## GSM System Architecture
GSM is the Public Land Mobile Network (PLMN)
- many providers can create network standard of GSM in one country
- components:
  - MS (Mobile Station): taken by a subscriber, contains:
    - mobile device (terminal)
    - smart card called Subscribe Identity Module (SIM)
    - user can have access to the services covered by a subscriber regardless of the terminal
  - BS (Base Station): controls the radio connection to Mobile Station
  - MSC (Mobile and Switching Center): switch connectionn mobile users, also between mobile users and PSTN
  - LR (Location Register): contains data on location of terminal
- subsystems:
  - RSS (Radio SubSystem): covers all aspects of radio
  - NSS (Network and Switching Subsystem):
    switching, call forwarding, handoff, location tracking
  - OSS (Operation and Support Subsystem): network management

## Radio SubSystem
Radio SubSystems (RSS): inludes the cell netwtork until the switches
Components:
  - Base Station Subsystem (BSS):
    - Base Transceiver Station (BTS): all the radio components, necessary for radio transmission (including antennas, transmitter, receiver)
    - Base Station Controller (BSC): switching between BTS, BTS control management of radio resources: map radio channels onto terrestrial channels A

BSS = BSC + sum(BTS) + connections

## GSM: cell network
- uses multiple carrier frequency
- different frequencies in neighboring cells
- cell sizes range from 100m to 35 km depending on the density of users, geography, power, transmitter, etc.

## Mobile Station
- Terminal for the use of GSM services
- Mobile station is composed of:
  - MT (Mobile Termination):
    - provides common functions used by all MS services
    - is a network termination point in the ISDN access network
  - TA (Terminal Adapter):
    - is used by the Terminal Equipment to access the mobile termination
    - hides radio specific characteristics
  - TE (Terminal Equipment):
    - perpheral device of MS, provides services to the user
    - does not contain GSM specific functions
  - SIM (Subscriber Identity Module):
    - personalize a mobile station, stores the user parameter
    - contains:
      - Authentication Key Ki
      - Personal Identification Number (PIN)
      - Personal Unlocking Key (PUK)
      - International Mobile Subscriber Identity (IMSI)
    - Dynamic information stored by MS
      - contains:
        - encryption Key
        - Temporary Mobile Subscriber Identity (TMSI)
        - Location Area Identity

## Network and Switching Subsystem
- Network and Switching subsystem is the main component of GSM network:
  - switching
  - mobility management
  - connections with other networks
  - system control
- Components:
  - Mobile Services Switching Center (MSC):
    controlls all connections via separate network to/from mobile terminal within the domain in MSC domain - several BSC can belong to a MSC
  - many BSCs can be managed by one MSC
- Database
  - important features: scalability, big size, small delays
- Home Location Register (HLR):
  Central database with static user data and dynamic data of all subscribers last VLR location (one operator can have many HLR):
    - data on user: Mobile Subscriber Integrated Services Digital Network (MSISDN), services subscribed (call forwarding, roaming, GPRS), International Mobile Subscriber Roaming Number (MSRN), the current VLR and MSC.
- Visitor Location Register (VLR):
  local dynamic database for a subset of HLR data, which contains data for all users who are currently in the domain of MSC attached to VLR

## Mobile Switching Center
- MSC (Mobile Switching Center) has a central role in GSM:
  - switching functions
  - network resource management
  - internetworking functions by means of Gateway MSC (GMSC)
  - integration of many databases
  - specific functions for paging and call forwarding
  - registration of location and providing information about the position
  - new services (fax, data transmissions)
  - supports of SMS (Short Message Service)
  - generation and forwarding of accounting and billing information

## Operation and Support Subsystem
- Operation and Support Subsystem (OSS) allws for central management of all GSM subsystems: uses the concept of TMN
- Components:
  - Authentication Centre AuC:
    - generates user specific authentication parameters on VLR request
    - authentication parameters are used for the authentication of the mobile terminals and for encryptyion of information by GSM radio interface
  - Equipment Identity Register (EIR)
    - registers GSM Mobile Terminals and user rights
    - stolen or damaged terminals cas be locked and sometimes even localized
  - Operation and Maintenance Center (OMC)
    - different possiblities to control the radio and network subsystem

## Handover
- Mobile Station goes out of range of BTS
- Load balancing
- Handover inside the cell: the interference in a single frequency can cause that BSC will change the carrier frequency

## Authentication
- Two functional units:
  - SIM card in mobile station
  - Authentication Center (AuC)
- The subscriber receives a secret key
- AuC generates a random number and sends it to the terminal

## Comminacation of data for GSM-1
- In standard the ability to transmit only 9.6 kb/s
- HSCSD [High-Speed Circuit Switched Data]
- GPRS [General Packet Radio Service]

# Satellite systems
The perigee is the closest point to the earth on the orbit, if satellite does not have circular orbit.
A geostationary satellite is one whose orbit around the Earth ensures a constant position over a selected point of the Earth's equator.
Geostationary satellite are typically used: for TV broadcast, for radio broadcast.
In satellite communications a radio channel defined as "downlink" means: from satellite to the earth.
In satellite communication, databases containing information about mobile stations are called: HLR, VLR.
In GPS system, for the error-free calculation on the position of a given object, access to a minimum is required: four satellites.

## Orbits
There are four types of satellite orbits that can be identified depending on the shape and diameter of the orbit:
  - GEO (GEostationary Orbit): geostationary orbit, 36 000 km above earth surface
  - LEO (Low Earth Orbit): 500 - 1500 km
  - MEO (Medium Earth Orbit) or ICO (Intermediate Circular Orbit): 6 000 - 20 000 km
  - HEO (Highly Elliptical Orbit): elliptical orbits

## GEO Systems
Advantages:
  - fixed antenna positions - no adjusting necessary
  - long lifetime (~15 years)
  - satellites usually cover a big area (34% of earth area), not possible to use the same frequency

Disadvantages:
  - high transmit power needed
  - high latency due to long distance
  - shading of signals in cities due to high buildings
  - in northern & southern regions are more problems on receiving due to low elevation above a latitude of 60 degrees
  - not useful for global coverage for small mobile phones mobile phones and data transmission

## LEO Systems
Low Earth Orbit (LEO) Systems
Advantages:
  - global radio coverage possible
  - low power transmit (1W)
  - delay of comparable to earth's conversion with a foreign (5 - 10 ms)
  - smaller footprints, better frequency reuse

Disadvantages:
  - handover necessary from one satellite to another
  - many satellites necessary for global coverage
  - more complex systems due to moving satellites

## MEO Systems
Medium Earth Orbit (MEO) Systems

Comparison to LEO
- slower moving satellites
- less satellites needed
- simpler system design
- for many connections no handover needed
- higher latency 70 - 80 ms

# Wireless Local Area Networks (WLAN)
In IEEE 802.11 networks, we have the following types of a network architecture: ad-hoc network, infrastructure network.
Bluetooth classes classify this technology according to: the ratiated power.
A Piconet is: in bluetooth - a set of devices connected in ad-hoc network. a network in which you can distinguish devices called "master" and "slave".
WPA is better than WEP.
In the 802.11 network the physical layer is realized as: the radio transmission, the infrared transmission.

- 802.11b - Wi-Fi 2 (2.4 - 2.5 GHz up to 11 Mb/s)
- 802.11a - Wi-Fi 1 (5 - 6 GHz up to 54 Mb/s)
- 802.11g - Wi-Fi 3 (2.4 GHz up to 54 Mb/s)
- 802.11n - Wi-Fi 4 (2.4; 5 - 6 GHz bands, up to 300 Mb/s or 600 Mb/s)
- 802.11ac - Wi-Fi 5 (5-6 GHz band up to 1 Gb/s)
- 802.11ax - Wi-Fi 6 (2.4 and 5GHz ISM band up to 10 530 Gb/s)

## 802.11 - architecture of infrastructure network
- Mobile STAtion (STA)
- Basic Service Set (BSS)
- Access Point (AP)
- Portal
- Distribution System (EES: Extended Service Set)
- EES has its own ESSID
- ESSID distinguishes different networks
- If a node wants to participate in the network, it must know the ESSID for WLAN communication
- The access points get connected to the network via Portal
- IEEE 802.11f specifies the inter-Access Point communication protocols

## 802.11 - MAC management
- Synchronization
  - try to find a LAN, stay within a LAN
- Power management
  - sleep mode without missing a message
  - periodic sleep, frame buffering, traffic measurements
- Association/Reassociation
  - integration into LAN
  - roaming, i.e. change networks by changing access points
  - scanning, i.e. active search for a network
- MIB - Management Information Base

## Bluetooth
CLasses:
| class   | power  | range    |
| ------- | ----    | ---- |
| class 1 | 100 mW | to 100 m |
| class 2 | 2.5 mW | to 10 m |
| class 3 | 1 mW | to 1 m |

- Technology of wireless network IEEE 802.15.1 with low power, short range.
- Non-directional.
- Connects small devices.
- to 40 Mb/s
- Electromagnetic interference from wireless LAN, corldess telephones, microwaves
- Protocol AC shall provide:
  - bugfixing
  - ARQ (Automatic Repeat Query - error control method)

## Piconet
- A set of devices connected in ad-hock network
- A single devices serves as coordinator, other devices are subordinates by the time of the existence of piconet
- Coordinator shall determine the sequence of frequencies subordinates must sync
- Each piconet has its own unique sequence of frequencies
- Participation in piconet = synchronization with a sequence of frequency
- Each piconet has one coordinator with maximum 7 subordinates at the same time

## Scatternet
Combination of multiple overlapping networks through a joint coordinating devices or slaves.
Communication between piconets.

## WEP
802.11 - Wired Equivalent Privacy
- cipher: RC4
- cipher based on XOR operation of data within a string of data encryption keys
- encryption keys generated from the WEP key and Initialization Vector (IV)
- manual key distribution

## WPA2
802.11i (AES-CCMP)
- cipher: AES

## WPA3
- encryption:
  - Personal: 128 bits
  - Enterprise - 192 bits
- authentication:
  - SAE (Simultaneous Authentication of Equals) protocol replaced PSK from WPA2. Dragonfly Handshake
  - PFS (Perfect Forward Secrecy) method - makes it impossible to decrypt historical network traffic backwards in order to find out the password.
- confidentiality:
  - PMF (Protected Management Frames) protects against fraudulent management frames sent to disrupt or hijack a user's session.

## WPA
- Pre-shared key
- Extensible Authentication Protocol
