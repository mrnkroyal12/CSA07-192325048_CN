# TASK A1 – Understand the Network and its Communication Requirements (7 Marks)

## A1.1 Identify the Network Components

| **Component**                          | **Class**             | **Role**                                                                          |
|----------------------------------------|-----------------------|-----------------------------------------------------------------------------------|
| PCs, laptops, phones                   | End device            | Create and consume data for users                                                 |
| Servers, network printers, lab systems | End device            | Provide or use file, print and lab services                                       |
| Network interface card (NIC)           | Interface in a device | Connects a device to the medium; holds its MAC address; sends and receives frames |
| Switch                                 | Intermediary          | Forwards frames within a LAN using MAC addresses                                  |
| Router / Layer-3 switch                | Intermediary          | Forwards packets between subnets using IP addresses                               |
| Wireless access point                  | Intermediary          | Connects Wi-Fi clients to the wired LAN                                           |
| UTP, optical fibre, radio              | Transmission link     | Carries electrical, optical or radio signals                                      |
| OS, drivers, protocols, applications   | Network software      | Controls the hardware and formats, addresses and delivers data                    |

**Accessing a file on the campus server:**

The file application on the student’s laptop sends a request. The
operating system adds a TCP header and an IP header, and the NIC places
the packet in an Ethernet or Wi-Fi frame. The frame passes through the
access point or access switch; a router or Layer-3 switch forwards the
packet to the server subnet. The server removes the headers, processes
the request and sends the file back the same way.

Laboratory to backbone: PCs connect by Cat 6 UTP to managed Gigabit
access switches. The access switch connects to the building distribution
(Layer-3) switch over a 1 Gbps or 10 Gbps uplink, and that switch
connects to the campus core over fibre.

## A1.2 Classify Networks and Connections

| **Type** | **Coverage and ownership**                | **Campus example**                            |
|----------|-------------------------------------------|-----------------------------------------------|
| PAN      | A few metres; personal                    | Phone to earbuds or laptop by Bluetooth       |
| LAN      | Room to campus; owned by the organisation | Labs, library, hostels and the campus network |
| MAN      | City-wide; provider or large organisation | Link to another campus in Chennai             |
| WAN      | Country or global; service providers      | Internet connection                           |

The university network is a campus LAN that reaches the outside world
through a provider’s MAN/WAN service. A point-to-point connection joins
exactly two devices (for example, the fibre between two building
switches). A multipoint connection shares one medium among several
devices (for example, many clients on one access point).

| **Location** | **Recommended**               | **Justification (mobility, bandwidth, reliability, cost, density)**                                                             |
|--------------|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| Library      | Wi-Fi, with wired PCs         | Users move around and use laptops and phones; several access points handle density; less cabling. Wire the fixed catalogue PCs. |
| Laboratories | Wired Ethernet                | Fixed PCs, high and predictable bandwidth, high reliability; cabling cost is justified. Wi-Fi only as a supplement.             |
| Hostels      | Wi-Fi, with a few wired ports | Many personal devices and evening peaks; dense access points on wired uplinks give mobility at moderate cost.                   |

## A1.3 Estimate the Required Link Capacity

Active systems = 40 × 0.70 = 28

Aggregate offered traffic = 28 × 3 Mbps = 84 Mbps

A 100 Mbps uplink at the 70% target carries 70 Mbps. Since 84 Mbps \> 70
Mbps (84% utilisation), it is not adequate.

Minimum capacity = 84 / 0.70 = 120 Mbps

**Recommendation: a 1 Gbps uplink, giving 84 / 1000 = 8.4% utilisation
and room for growth.**

**Alternative Concept Analysis: shared hub**

- A hub repeats every signal to all ports, so all systems form one
  collision domain and run half-duplex under CSMA/CD.

- Only one system can transmit successfully at a time. Simultaneous
  transmissions collide and are resent after a random back-off, which
  adds delay and lowers throughput.

- Ideal share = 100 / 28 = 3.57 Mbps per active system. Real throughput
  is lower, and an 84 Mbps offered load would heavily congest the
  segment.

- With a full-duplex switch, each port is its own collision-free link of
  100 Mbps in each direction. The shared limit becomes the uplink: with
  1 Gbps, the equal share is 1000 / 28 = 35.7 Mbps.
