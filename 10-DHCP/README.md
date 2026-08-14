# 🌐 Dynamic Host Configuration Protocol (DHCP)

## 📌 What is DHCP?

DHCP (**Dynamic Host Configuration Protocol**) is a network protocol that automatically provides devices with IP addresses and other network configuration information.

Without DHCP, a network administrator would need to manually configure every device.

DHCP can automatically provide:

- IP address
- Subnet maska
- Default gateway
- DNS server
- Domain name
- Hostname
- NTP server
- Other network options

Example:

```text
IP Address:      192.168.1.20
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
DNS Server:      8.8.8.8
```

---

# 🎯 Why DHCP is Important

DHCP is important because it makes IP address management automatic.

### Main benefits:

1. **Reduces administrative work**  
   The administrator does not have to configure every client manually.

2. **Reduces errors**  
   DHCP prevents many IP configuration mistakes such as duplicate IP addresses.

3. **Efficient IP management**  
   Unused addresses can be returned to the DHCP pool and assigned to other clients.

4. **Scalability**  
   DHCP can manage hundreds or thousands of devices.

5. **Supports mobility**  
   Devices can connect to different networks and automatically receive the correct IP configuration.

---

# 🔄 DHCP and BOOTP

DHCP is an enhancement of an older protocol called **BOOTP (Bootstrap Protocol)**.

DHCP provides more dynamic and flexible IP configuration than BOOTP.

---

# 📡 How DHCP Works

When a client first connects to a network, it normally does not have an IP address.

The client therefore sends a broadcast looking for a DHCP server.

The normal DHCPv4 process is called:

# DORA

```text
D = Discover
O = Offer
R = Request
A = Acknowledgment
```

The complete process is:

```text
Client                         DHCP Server
  |                                  |
  |------ DHCP Discover ------------>|
  |                                  |
  |<------- DHCP Offer --------------|
  |                                  |
  |------ DHCP Request ------------->|
  |                                  |
  |<------- DHCP ACK ----------------|
  |                                  |
  |       IP configuration           |
  |       is now usable              |
```

---

# 1️⃣ DHCP Discover

The client broadcasts a DHCP Discover message.

The client is basically asking:

> "Is there a DHCP server available?"

```text
Client
   |
   | DHCP Discover
   | Broadcast
   ↓
DHCP Server
```

---

# 2️⃣ DHCP Offer

The DHCP server responds with an available IP address and other configuration information.

```text
Client
   ↑
   | DHCP Offer
   |
DHCP Server
```

Example:

```text
IP Address:      192.168.1.20
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.1.1
DNS Server:      8.8.8.8
```

---

# 3️⃣ DHCP Request

The client chooses an offer and requests the offered configuration.

```text
Client
   |
   | DHCP Request
   ↓
DHCP Server
```

The client is basically saying:

> "I want to use this IP configuration."

---

# 4️⃣ DHCP Acknowledgment

The DHCP server confirms the assignment.

```text
Client
   ↑
   | DHCP ACK
   |
DHCP Server
```

The client can now use the assigned IP configuration.

---

# 🧠 DORA in Simple English

```text
Discover       → Client looks for DHCP server
Offer          → Server offers an IP address
Request        → Client requests the offered IP
Acknowledgment  → Server approves the assignment
```

Remember:

**DORA = Discover → Offer → Request → Acknowledgment**

---

# ⏳ DHCP Lease

A DHCP IP address is normally not permanent.

The address is given to the client for a specific amount of time called a:

**DHCP Lease**

Example:

```text
Lease Time = 8 hours
```

The client can use the IP address during the lease period.

Before the lease expires, the client attempts to renew it.

---

# 🔄 DHCP Lease Renewal

A DHCP client normally begins trying to renew its lease around halfway through the lease period.

Example:

```text
Lease = 8 hours

0h ---------------- 4h ---------------- 8h
                     ↑
                Renewal begins
```

If renewal succeeds, the client continues using the IP address.

---

# ⚠️ What Happens if DHCP Fails?

If a client cannot obtain an IPv4 address from a DHCP server, some operating systems may automatically assign themselves an **APIPA** address.

APIPA uses:

```text
169.254.0.0/16
```

Example:

```text
169.254.10.25
```

An APIPA address normally provides only limited local communication and does not provide normal access to other networks.

---

# 📋 DHCP Usage Scenarios

DHCP is commonly used in four situations:

### 1. Initial Client Connection

A new device connects to the network and requests an IP address.

### 2. IP Usage Extension

The client renews its DHCP lease.

### 3. Client Reboot

The client may request confirmation or renewal of its previous IP configuration.

### 4. Client Disconnection

The client can release its DHCP lease when leaving the network.

---

# ⚙️ DHCP Options

DHCP Options allow the DHCP server to provide additional information to clients.

Common options include:

```text
Option 3  → Default Gateway
Option 6  → DNS Server
Option 15 → Domain Name
Option 42 → NTP Server
```

DHCP can also provide information about:

- DNS servers
- NTP servers
- Mail servers
- Printer servers
- Boot servers
- Boot filenames

This is useful for:

- IP phones
- Wireless Access Points
- PXE clients
- Automatically installed systems

---

# 🌐 DHCP in Wired and Wireless Networks

DHCP works in both wired and wireless networks.

### Wired Network

```text
PC
 |
Switch
 |
DHCP Server
```

### Wireless Network

```text
Laptop
   |
 Wi-Fi
   |
Access Point
   |
Switch
   |
DHCP Server
```

The DHCP process is essentially the same.

The main difference is how the client connects to the network.

---

# 🔀 DHCP Relay

A DHCP client normally sends a broadcast to discover a DHCP server.

Routers normally do not forward broadcasts between different networks.

Therefore, when the DHCP server is located on another subnet, we use a **DHCP Relay Agent**.

Example:

```text
Client LAN
192.168.10.0/24
      |
      |
   Router
      |
      |
DHCP Server
192.168.20.10
```

On a Cisco router:

```text
Router(config)# interface GigabitEthernet0/0
Router(config-if)# ip helper-address 192.168.20.10
```

The router receives the client's DHCP request and forwards it toward the DHCP server.

### Important:

```text
DHCP Server on same subnet
        ↓
No relay required

DHCP Server on different subnet
        ↓
DHCP relay required
```

---

# 🖥️ DHCP Server

A DHCP server is a device or system responsible for assigning IP configuration to clients.

DHCP servers can run on:

- Cisco routers
- Linux servers
- Windows Server
- Enterprise network appliances
- Other DHCP server platforms

---

# 🔢 DHCP Pool

A DHCP server uses an address pool containing IP addresses that can be assigned to clients.

Example:

```text
Network:
192.168.1.0/24

Default Gateway:
192.168.1.1

DHCP Pool:
192.168.1.10 - 192.168.1.100
```

Clients may receive:

```text
PC1 → 192.168.1.10
PC2 → 192.168.1.11
PC3 → 192.168.1.12
PC4 → 192.168.1.13
```

The DHCP server keeps track of which addresses are currently leased.

---

# 🔐 DHCP Failover

DHCP can use redundant servers to improve availability.

Instead of having only one DHCP server:

```text
             DHCP Clients
                  |
               Network
               /     \
              /       \
       DHCP Server 1  DHCP Server 2
          Primary        Backup
```

If one server fails, the other server can continue providing DHCP service.

This improves:

- Availability
- Reliability
- Resilience
- Load distribution

---

# 🚨 DHCP Server Failure

Without redundancy:

```text
DHCP Server ❌
      |
      X
      |
New Client
```

New clients may not receive an IP address.

This can affect:

- Computers
- IP phones
- Wireless clients
- Printers
- Other network devices

With redundant DHCP servers:

```text
             Clients
             /     \
            /       \
       DHCP 1      DHCP 2
          ✓          ✓
```

The network has greater availability.

---

# 🔧 Cisco Router as a DHCP Server

A Cisco router can act as a DHCP server.

Example topology:

```text
                Router
             192.168.1.1
                  |
                  |
               Switch
             /    |    \
            /     |     \
          PC1    PC2    PC3
```

The router provides DHCP services to the PCs.

---

# 🛠️ Cisco DHCP Configuration

## Step 1 — Configure Router Interface

```text
Router> enable
Router# configure terminal

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

---

## Step 2 — Exclude Addresses

```text
Router(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
```

These addresses will not be assigned to DHCP clients.

For example:

```text
192.168.1.1  → Gateway
192.168.1.2  → Reserved
192.168.1.3  → Reserved
...
192.168.1.10 → Reserved
```

---

## Step 3 — Create DHCP Pool

```text
Router(config)# ip dhcp pool LAN
```

`LAN` is simply the name of the DHCP pool.

---

## Step 4 — Configure Network

```text
Router(dhcp-config)# network 192.168.1.0 255.255.255.0
```

This tells the router which network the DHCP pool belongs to.

---

## Step 5 — Configure Default Gateway

```text
Router(dhcp-config)# default-router 192.168.1.1
```

This tells clients which router to use to reach other networks.

---

## Step 6 — Configure DNS

```text
Router(dhcp-config)# dns-server 8.8.8.8
```

This tells clients which DNS server they should use.

---

# 📋 Complete Cisco DHCP Configuration

```text
Router> enable
Router# configure terminal

Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.1.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit

Router(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10

Router(config)# ip dhcp pool LAN
Router(dhcp-config)# network 192.168.1.0 255.255.255.0
Router(dhcp-config)# default-router 192.168.1.1
Router(dhcp-config)# dns-server 8.8.8.8
Router(dhcp-config)# exit

Router(config)# end
Router# copy running-config startup-config
```

---

# 🖥️ Configure the PCs

On each PC in Cisco Packet Tracer:

```text
Desktop
   ↓
IP Configuration
   ↓
DHCP
```

The PC should automatically receive an IP address.

Example:

```text
PC1 → 192.168.1.11
PC2 → 192.168.1.12
PC3 → 192.168.1.13
```

---

# 🔍 DHCP Verification Commands

Check DHCP bindings:

```text
show ip dhcp binding
```

Check DHCP pool:

```text
show ip dhcp pool
```

Check DHCP statistics:

```text
show ip dhcp server statistics
```

Check the configuration:

```text
show running-config
```

Check the router interface:

```text
show ip interface brief
```

---

# 🧪 Connectivity Test

From a PC:

```text
ping 192.168.1.1
```

Expected:

```text
Reply from 192.168.1.1
```

Test another PC:

```text
ping 192.168.1.12
```

If replies are received, the clients can communicate successfully.

---

# 🔍 Example DHCP Binding

Command:

```text
show ip dhcp binding
```

Example output:

```text
IP address       Client-ID
192.168.1.11     PC1
192.168.1.12     PC2
192.168.1.13     PC3
```

This shows which IP addresses have been assigned to clients.

---

# 📦 Practical Lab Requirements

- Cisco Router
- Cisco Switch
- 3 PCs
- Cisco Packet Tracer

---

# 🎯 Lab Objective

Configure a Cisco router as a DHCP server and allow PCs to automatically receive:

- IP address
- Subnet mask
- Default gateway
- DNS server

---

# 📸 Project Structure

```text
DHCP-Lab
│
├── README.md
│
└── Screenshots
    │
    ├── topology.png
    ├── router-interface.png
    ├── dhcp-configuration.png
    ├── pc1-dhcp.png
    ├── pc2-dhcp.png
    ├── pc3-dhcp.png
    ├── dhcp-binding.png
    └── connectivity-test.png
```

---

# 🧠 Important DHCP Terms

| Term | Meaning |
|---|---|
| DHCP | Automatically provides IP configuration |
| DHCP Server | Device that assigns IP configuration |
| DHCP Client | Device requesting IP configuration |
| DHCP Pool | Range of IP addresses available for clients |
| Lease | Temporary assignment of an IP address |
| DORA | Discover, Offer, Request, Acknowledgment |
| DHCP Option | Additional configuration information |
| DHCP Relay | Forwards DHCP requests between networks |
| APIPA | Automatic IPv4 address in 169.254.0.0/16 |
| DHCP Failover | Redundant DHCP servers |
| Static IP | Manually configured IP address |

---

# 🔥 DHCP vs Static IP

| Feature | DHCP | Static IP |
|---|---|---|
| Configuration | Automatic | Manual |
| Administration | Easy | More work |
| IP Address | Usually leased | Manually assigned |
| Scalability | Excellent | More difficult |
| Human Errors | Lower | Higher |
| Common Usage | PCs, phones, clients | Servers, routers, printers |

---

# 📚 What I Learned

- What DHCP is.
- Why DHCP is important in networking.
- How DHCP automatically assigns IP addresses.
- How the DORA process works.
- What a DHCP lease is.
- How DHCP options work.
- What APIPA is.
- How DHCP works in wired networks.
- How DHCP works in wireless networks.
- Why DHCP relay is needed between different networks.
- How DHCP failover provides redundancy.
- How to configure a Cisco router as a DHCP server.
- How to verify DHCP bindings.
- How to troubleshoot basic DHCP problems.

---

# 🧠 Key Concept to Remember

```text
             DHCP PROCESS

Client
   |
   | 1. Discover
   ↓
DHCP Server
   |
   | 2. Offer
   ↓
Client
   |
   | 3. Request
   ↓
DHCP Server
   |
   | 4. Acknowledgment
   ↓
Client receives:
   |
   ├── IP Address
   ├── Subnet Mask
   ├── Default Gateway
   └── DNS Server
```

# 🎓 Conclusion

DHCP is a fundamental network service that automatically provides devices with the IP configuration required to communicate.

Instead of manually configuring every device, the network administrator configures a DHCP server once, and the server manages IP addressing automatically.

The most important concept is:

```text
DORA

Discover
   ↓
Offer
   ↓
Request
   ↓
Acknowledgment
```

**DHCP = Automatic IP configuration for network devices.**