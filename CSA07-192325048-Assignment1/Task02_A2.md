# TASK A2 – Select the Network Model, Topology and Standards (5 Marks)

## A2.1 Compare Network Topologies

| **Topology** | **Effect of failure**                                      | **Fault isolation and scalability**          | **Cabling and cost**      | **Performance**                |
|--------------|------------------------------------------------------------|----------------------------------------------|---------------------------|--------------------------------|
| Bus          | Main cable break can stop the whole segment                | Hard to isolate; poor scaling                | Least cable; low cost     | Falls as users are added       |
| Star         | One cable fails: one node. Central switch fails: all nodes | Easy to isolate; scales up to port count     | More cable; moderate cost | Good with a switch             |
| Ring         | A break stops a basic ring unless protected                | Moderate isolation; adding nodes disrupts it | Moderate                  | Predictable, but shared        |
| Mesh         | Traffic uses another path                                  | Very resilient; full mesh scales poorly      | Most cable; highest cost  | High                           |
| Tree         | A branch or parent switch failure cuts off that branch     | Easy to isolate; scales very well            | Moderate to high          | Good if uplinks are sized well |

Recommendation: star for each laboratory floor, because one faulty cable
affects only one PC and new PCs are easy to add. Tree (hierarchical
core–distribution–access) between buildings, with redundant fibre links
to the core, so it scales without the cost of a full mesh.

## A2.2 Relate the OSI Model to Data Communication

| **Layer**      | **Function when printing the document**           | **Protocol / data unit**  |
|----------------|---------------------------------------------------|---------------------------|
| 7 Application  | Gives the application access to the print service | IPP; data                 |
| 6 Presentation | Formats, compresses or encrypts the document      | PDF/PostScript, TLS; data |
| 5 Session      | Opens, manages and closes the dialogue            | Session control; data     |
| 4 Transport    | End-to-end delivery, segmentation, port numbers   | TCP; segment              |
| 3 Network      | Logical addressing and routing between buildings  | IP; packet                |
| 2 Data Link    | Framing, MAC addressing, error detection          | Ethernet / Wi-Fi; frame   |
| 1 Physical     | Sends bits as radio, electrical or light signals  | 1000BASE-T, fibre; bits   |

Encapsulation: going down the layers at the laptop, each layer adds its
control information (data → segment → packet → frame → bits).
Decapsulation: the printer removes it in reverse order. Ethernet framing
happens at Layer 2 and physical signalling at Layer 1.

## A2.3 Protocols, Standards and Reference Models

A protocol is a set of rules for communication, such as message format
and order (TCP, IP). A standard is an agreed, published specification
that products follow (IEEE 802.3).

- ISO publishes international standards, including the OSI reference
  model.

- IEEE defines LAN and MAN standards, such as 802.3 Ethernet and 802.11
  Wi-Fi.

- IETF publishes Internet standards as RFCs, such as IP and TCP.

| **OSI layers**                     | **TCP/IP layer**      |
|------------------------------------|-----------------------|
| Application, Presentation, Session | Application           |
| Transport                          | Transport             |
| Network                            | Internet              |
| Data Link, Physical                | Network Access (Link) |

Interoperability standards let switches, routers, computers and access
points from different vendors work together, avoid vendor lock-in and
simplify expansion and repair.

**Alternative Concept Analysis: troubleshooting with only TCP/IP**

There are four broader layers instead of seven. Cable and framing faults
are both checked in the Network Access layer, and session and
presentation faults are checked in the Application layer. This is
quicker but less precise.

| **Fault**         | **Example**                  | **How it is located**                    | **TCP/IP layer** |
|-------------------|------------------------------|------------------------------------------|------------------|
| Physical link     | Unplugged or damaged cable   | Link LED off; interface shows down       | Network Access   |
| Network layer     | Wrong default gateway        | Local ping works; remote ping fails      | Internet         |
| Application layer | Print or web service stopped | Ping works; the service does not respond | Application      |

Testing one layer at a time (link, then IP, then service) rules out
working layers and narrows the fault location.
