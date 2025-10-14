Why do programmers use hex
https://www.youtube.com/watch?v=dPxCGlW9lfM&ab_channel=JacobSorber
## Network
- Multiple computers connected
- Computers can share information, send and receive
- Network Media:
	- Pathways that connect computers
	- Coaxial cables
	- Ethernet cables
	- Fiber optic cables
	- Wifi signal
- Network Interface
	- Point where two different systems interact with each other
	- Network Interface Card (NIC)
		- Expansion Card
		- Internal
	- Wireless adapter
		- External
- Network Protocols
	- Rules of transmission
	- OS level
	- TCP - Transmission Control Protocol
	- UDP - User Diagram Protocol

## Network Ports
- Unique number OS assigns to different types of network traffic
- Like mailboxes
- 65535 possible port numbers, not all are used, 16 bit number
- Well known ports are on 0 - 1023
- 21 - FTP File Transfer Protocol
- 22 - SSH Secure Shell
- 23 - Telnet, unsecure connection, **deprecated**
- 25 - SMTP Simple Mail Transfer Protocol, **deprecated**
- 53 - DNS Domain Name System, maps domain name to IP address
- 80 - HTTP Hypertext Transfer Protocol, web servers
- 110 - POP3 Post Office Protocol Version 3, incoming email, **deprecated**
- 143 - IMAP Internet Message Access Protocol - receiving email, phased out
- 443 - HTTPS Hypertext Transfer Protocol Secure
- 587 - SMTP Simple Mail Transfer Protocol, outgoing email

![[Pasted image 20250209180917.png]]
## Network Addresses
### Physical Address
- Media Access Control (MAC) Address
- Unique
- Hardcoded into NIC
- Permanent
- 6 bytes / 48 bits, separated by dashes or colons
- Usually hexadecimal
- 70:D9:5B:36:C2:EE
- Used by switches on a LAN
### Logical Address
- Internet Protocol (IP) Address
- Determined by software
- Can change, flexible
- Can be static or dynamic
- Used by routers
- Changed manually, network admin
- Changed automatically, DHCP Dynamic Host Configuration Protocol, used by businesses
- IPv4 most common
- 4 octets (Octet group of 8 bits), 32 bits
- 4 billion possible IPv4 addresses
- 192.168.1.1, dotted decimal notation
- 131.107.2.200
- 10000011.01101011.00000010.11001000
- IPv6 newer
- 8 sets of 4 hexadecimal numbers
- 59C2:339A:0000:4BE5:C12D:6842:1F3E:09E2
- 340 undecillion addresses, 1 followed by 36 zeros

## Network Models
### Client-Server
- Client requests
- Server responds
- More clients than servers
- Servers usually more powerful
- Web server architecture
### Peer-To-Peer
- All computers are equal
- All can request and respond
- Limited to quality of weakest computer
- Video streaming
- Gaming
- Blockchain

## Network Sizes
### Personal Area Network (PAN)
- Short-range, direct connection
- Bluetooth
- Bluetooth earbuds, wireless speakers, car connection

### Local Area Network (LAN)
- Computers are physically close
- Usually same building
- Connected using switches
- All devices share internet connection through single shared router
- Intranet
	- Private LAN
	- Mini internet
	- Computers can share information without connecting to internet
- Remote access to other computers in LAN
- Sharing resources

### Wide Area Network (WAN)
- Set of connected LANs
- Internet
- LANs are connected with routers
- Span large geographical area, like country or continent
- Typically managed from central location
- VPN - Allows user to securely connect to WAN

### Metropolitan Area Network (MAN)
- Multiple LANs form centralized network
- Neighborhood sized
- College campus

[LAN WAN SUBNET](https://www.youtube.com/watch?v=NyZWSvSj8ek&ab_channel=PowerCertAnimatedVideo)
## Network Devices

### Switch
- Connects devices on a LAN
- More precise hubs
- Send information to exact device using MAC addresses
- 4 - 96 connection ports
- At least 1 RJ-45 port (ethernet port) to connect to router
- Power over Ethernet (PoE) sends electricity through RJ-45
- Unmanaged switch
	- No configuration, regular
- Managed switch
	- User can configure
	- VLAN, virtual LAN - small separate network on LAN

### Router
- Connects a LAN to a WAN
- LAN ports to physically connect to hosts
- Radio antenna to connect to devices wirelessly
- WAN port connects to ISPs network
- Keeps track of devices IP addresses
- DHCP
- Consumer routers, weaker
- Commercial routers, stronger
[What is DHCP](https://www.youtube.com/watch?v=ldtUSSZJCGg&ab_channel=TeltonikaNetworks)
### Modem
- Converts analog signal to digital
- Modulation digital to analog
- Demodulation analog to digital
- Connects router to ISP
- Usually provided by ISP

### Firewall
- Filters network traffic
- Can be built into router
- Can be separate physical device
- Can manage VPN to encrypt data

### Access Point (AP)
- Allow wireless / devices to connect to network
- Device can be wirelessly or wired connection to router
- Can extend wifi
- A bunch of APs called a mesh network

## Wireless Network

### Latency
- Ping
### Attenuation
- Degradation of signal over length
- With wireless, is caused by physical objects
- Walls, ceilings, trees
### Interference
- Unwanted signals colliding
- Distorts signal
- Microwaves, baby monitors, neighbors wifi, bluetooth all similar
### Wireless Bands / Wi-Fi Standards
- Wifi uses electromagnetic radiation
- Radio signals can exist in multiple frequencies
- Amplitude (peak and trough)
- Period (wavelength)
- Phase (position of wave at point in time, slope)
![](data:image/png;base64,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)
- Wireless band
	- Specific range of radio frequencies
- 2.4 GHz
	- Busy street
	- Cordless phones
	- Bluetooth
	- Microwaves
	- Bigger wave lengths
	- Slower connection
	- Can travel further
- 5 GHz
	- Toll road
	- Less traffic
	- Smaller wave lengths
	- Faster connection
	- Cannot travel as far
- 6 GHZ 
	- Smallest wave lengths
	- Fastest
	- Smallest signal size
- Wi-Fi 3 / 802.11g / up to 54 Mbps / 2.4GHz
- 4G / 802.11n (4G) / up to 600 Mbps / 2.4 and 5
- 802.11ac (5G) / up to 6.9 Gbps / 5
- 802.11ax (6G and 6GE) / up too 9.6 Gbps / 2.4, 5, 6

[How Does wifi work](https://www.youtube.com/watch?v=xmabFJUKMdg&ab_channel=BBCEarthScience)
[2.4 vs 5 GHz wifi](https://www.youtube.com/watch?v=J_bf_KE5llQ&ab_channel=PowerCertAnimatedVideos)
### Security
- Wired Equivalent Privacy (WEP)
	- 64 / 128 bit encryption
	- Deprecated
	- Exactly 10 hexadecimal characters for password
- Wi-Fi Protected Access (WPA)
	- 256 bit encryption
	- WPA2 uses AES
	- Current standard WPA3
- Change SSID Service Set Identifiers
	- Change wifi ID
	- Change default password
	- Pre-shared key: password used in offices to access wifi
### WLAN
- Wireless Local Access Network
- Router emits signal, all personal devices connect
### NFC Near Field Communication
- Devices must be 2 inches apart
- Smartphones, pay

## Virtualization

### Cloud
- Using a 3rd party's resources to access technology
- Software as a Service (SaaS)
	- Applications
- Platform as a Service (PaaS)
	- OS
	- Development tools
	- Environments
- Infrastucture as a Service (IaaS)
	- Virtualization
	- Physical server hardware
	- Storage
	- Networking devices and services
	- Physical security

### Virtualization
- Host a guest OS

### Hypervisors
- Software that interfaces host OS
#### Type 1
- Bare-metal hypervisor
- Works directly with physical hardware resources
- Does not require OS
![Type 1 hypervisor.](https://cdn.testout.com/_version_1013/tech-plus-fc0-u71-en-us/en-us/resources/text/t_guest_os/5240-1595609380822-hypervisor-type1.png)

#### Type 2
- Works with OS to obtain resources
- Like an application
- Containerization
	- Special type of Type 2
	- Portable VMs
	- Use images
	- Docker
![Type 2 hypervisor.](https://cdn.testout.com/_version_1013/tech-plus-fc0-u71-en-us/en-us/resources/text/t_guest_os/7904-1595609300147-hypervisor-type2.png)