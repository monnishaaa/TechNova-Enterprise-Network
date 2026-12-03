# 🌐 Enterprise Network Design and Configuration – TechNova Solutions

A small enterprise network designed and configured using **Cisco Packet Tracer** to connect the HR, IT, and Finance departments of TechNova Solutions. The project demonstrates practical networking concepts, including IPv4 addressing, router configuration, DHCP, DNS, HTTP services, and interdepartmental communication.

---

## 📌 Overview

This project simulates an enterprise network environment where multiple departments are connected through a central router.

Each department operates on a separate IP network, allowing devices to communicate with other departments through router-based connectivity.

The network also includes a centralized server configured to provide DNS and HTTP services.

The network consists of:

- 🏢 HR Department – 5 PCs
- 💻 IT Department – 5 PCs
- 💰 Finance Department – 5 PCs
- 🌐 Cisco Router – 1
- 🔀 Cisco Switches – 3
- 🖥️ Centralized Server – 1

---

## 🚀 Features

### 🌐 Network Design

- Designed an enterprise network topology using Cisco Packet Tracer.
- Connected three departments through a central router.
- Used separate IPv4 networks for HR, IT, and Finance.
- Configured router interfaces for communication between departments.

### 🔧 Router Configuration

- Configured Gigabit Ethernet interfaces.
- Assigned IP addresses to router interfaces.
- Enabled interfaces using `no shutdown`.
- Verified interface status and routing information.

### 📡 DHCP Configuration

- Configured the router as a DHCP server.
- Created separate DHCP pools for HR, IT, and Finance.
- Enabled automatic IP address allocation for 15 PCs.
- Configured default gateways and DNS server addresses.
- Verified assigned addresses using DHCP binding information.

### 🌍 DNS Configuration

- Enabled DNS service on the centralized server.
- Created an A record for `www.technova.com`.
- Mapped the domain name to the server IP address.
- Verified domain name resolution using the `ping` command.

### 🖥️ HTTP Web Server

- Enabled HTTP service on the server.
- Created a basic company webpage for TechNova Solutions.
- Accessed the webpage through a web browser using the configured domain name.

### 🔍 Network Testing

- Verified communication between department networks.
- Tested connectivity between PCs and the default gateways.
- Checked DHCP address assignments.
- Verified DNS resolution and HTTP webpage access.

---

# 🛠️ Technologies and Tools Used

## Network Simulation

- Cisco Packet Tracer

## Networking Concepts

- IPv4 Addressing
- Subnet Masking
- Default Gateway
- Router Configuration
- Switching
- DHCP
- DNS
- HTTP
- Interdepartmental Routing
- Network Connectivity Testing

## Network Devices

- Cisco 2911 Router
- Cisco 2960 Switches
- End Devices (PCs)
- Server

---

# 📂 Project Structure

```text
TECHNOVA-ENTERPRISE-NETWORK
│
├── TechNova_Enterprise_Network.pkt
│
├── Project_Report.pdf
│
├── Configuration
│   └── router-configuration.txt
│
├── Screenshots
│   ├── 01-Network-Topology.png
│   ├── 02-Router-Interfaces.png
│   ├── 03-Routing-Table.png
│   ├── 04-DHCP-Pools.png
│   ├── 05-DHCP-Bindings.png
│   ├── 06-Interdepartment-Ping.png
│   ├── 07-DNS-Test.png
│   └── 08-TechNova-Website.png
│
└── README.md
```

---

# 🌐 Network Addressing Scheme

The network uses three separate IPv4 networks with a `/24` subnet mask.

| Department | Network Address | Default Gateway |
|---|---|---|
| HR | 192.168.10.0/24 | 192.168.10.1 |
| IT | 192.168.20.0/24 | 192.168.20.1 |
| Finance | 192.168.30.0/24 | 192.168.30.1 |

**Centralized Server Configuration**

| Parameter | Configuration |
|---|---|
| IP Address | 192.168.20.100 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.20.1 |
| DNS Server | 192.168.20.100 |
| Domain Name | www.technova.com |

---

# ⚙️ Router Configuration

The router was configured with three Gigabit Ethernet interfaces to connect the department networks.

### Interface Configuration

```bash
enable
configure terminal

interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/1
ip address 192.168.20.1 255.255.255.0
no shutdown
exit

interface gigabitEthernet 0/2
ip address 192.168.30.1 255.255.255.0
no shutdown
exit

end
```

### Verification

```bash
show ip interface brief
show ip route
```

---

# 📡 DHCP Configuration

The router was configured to assign IP addresses automatically to PCs in all three departments.

### DHCP Excluded Addresses

```bash
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20
ip dhcp excluded-address 192.168.20.100
```

### HR DHCP Pool

```bash
ip dhcp pool HR_POOL
network 192.168.10.0 255.255.255.0
default-router 192.168.10.1
dns-server 192.168.20.100
```

### IT DHCP Pool

```bash
ip dhcp pool IT_POOL
network 192.168.20.0 255.255.255.0
default-router 192.168.20.1
dns-server 192.168.20.100
```

### Finance DHCP Pool

```bash
ip dhcp pool FINANCE_POOL
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 192.168.20.100
```

### DHCP Verification

```bash
show ip dhcp pool
show ip dhcp binding
```

---

# 🌍 DNS Configuration

DNS service was enabled on the centralized server.

An A record was created with the following details:

| Record Type | Domain Name | IP Address |
|---|---|---|
| A Record | www.technova.com | 192.168.20.100 |

The domain name was tested from a department PC using:

```bash
ping www.technova.com
```

---

# 🖥️ HTTP Web Server Configuration

HTTP service was enabled on the centralized server.

A basic company webpage was created with the following content:

- Welcome to TechNova Solutions
- Enterprise Network
- HR, IT and Finance departments

The webpage was accessed through the browser using:

```text
http://www.technova.com
```

---

# 📸 Screenshots

The following screenshots demonstrate the network implementation and testing performed in Cisco Packet Tracer.

## 1. Network Topology

Complete enterprise network topology showing the router, three department switches, 15 PCs, and centralized server.

<img width="940" height="587" alt="image" src="https://github.com/user-attachments/assets/37255edf-9bac-4bff-82c7-d957d183415a" />


---

## 2. Router Interface Configuration

Verification of router interface IP addresses and operational status.

<img width="1365" height="720" alt="Screenshot 2026-11-23 105453" src="https://github.com/user-attachments/assets/cd72a523-9eae-42f8-b29f-95878f380050" />


---

## 3. Routing Table

Routing table showing the three directly connected department networks.

<img width="940" height="497" alt="image" src="https://github.com/user-attachments/assets/246894e3-24ee-4504-bf0a-6b841bf7831b" />


---

## 4. DHCP Pool Configuration

Verification of DHCP pools configured for HR, IT, and Finance.

<img width="1365" height="722" alt="Screenshot 2026-11-23 105621" src="https://github.com/user-attachments/assets/52c70fed-cfad-414e-b0fb-b326e06e32d6" />


---

## 5. DHCP Binding Information

Displays the IP addresses automatically assigned to the department PCs.

<img width="1365" height="722" alt="Screenshot 2026-11-23 105712" src="https://github.com/user-attachments/assets/1eb42c4e-b263-4a9c-8e07-c76d6765357c" />

---

## 6. Interdepartmental Connectivity

Successful ping tests demonstrating communication between different department networks.


<img width="940" height="498" alt="image" src="https://github.com/user-attachments/assets/ac90bb77-350a-4b7f-aad0-d0d303bd24ab" />


---

## 7. DNS Resolution

Successful domain name resolution of `www.technova.com` to the centralized server.

<img width="1365" height="720" alt="Screenshot 2026-11-23 105742" src="https://github.com/user-attachments/assets/851be5cd-dcc9-4bc4-983d-a649b2c5f5f8" />


---

## 8. TechNova Company Webpage

The company webpage hosted on the centralized HTTP server and accessed through a department PC.

<img width="1364" height="721" alt="Screenshot 2026-11-23 105837" src="https://github.com/user-attachments/assets/abf028b5-dc0d-4d84-b6b5-6905d704a0ef" />


---

# 🔄 Network Workflow

```text
              TechNova Solutions
                      |
                Cisco Router
                      |
        +-------------+-------------+
        |             |             |
       HR             IT          Finance
        |             |             |
     Switch 1       Switch 2      Switch 3
        |             |             |
      5 PCs         5 PCs         5 PCs
                      |
                Central Server
                      |
                 DNS + HTTP
                      |
               www.technova.com
```

---

# 📊 Project Results

- Successfully designed and implemented a three-department enterprise network.
- Established communication between HR, IT, and Finance networks.
- Configured DHCP to automatically assign IP addresses to 15 PCs.
- Implemented DNS-based domain name resolution.
- Hosted and accessed a company webpage using HTTP.
- Verified network connectivity through ping tests.

---

# 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Designing and configuring a small enterprise network.
- Working with Cisco routers and switches.
- Understanding IPv4 addressing and subnetting.
- Configuring DHCP pools and automatic IP allocation.
- Implementing DNS and HTTP services.
- Testing network connectivity and troubleshooting configuration issues.

---

# 🚀 Future Enhancements

- Implement VLANs to logically separate department networks.
- Configure inter-VLAN routing.
- Apply Access Control Lists (ACLs) to control network traffic.
- Implement network security policies.
- Add a multi-branch network using static or dynamic routing.
- Explore network monitoring and troubleshooting tools.

---

# 👩‍💻 Author

**Monisha Pavendan**

B.E. Electronics and Communication Engineering

GitHub: [monnishaaa](https://github.com/monnishaaa)

---

# 📄 License

This project was developed for educational and practical networking purposes.
