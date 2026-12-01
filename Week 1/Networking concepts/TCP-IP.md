## TCP/IP Model Overview

* **Definition:** Older than the OSI model, the **TCP/IP model** serves as the foundation for real-world networking.
* **4 Official Layers (RFC 1122):** **Application**, **Transport**, **Internet**, and **Network Interface** — together covering the same functions as the 7 OSI layers.
* **5-Layer Variation:** Some modern sources split the **Network Interface** layer into **Data Link** and **Physical** layers (matching OSI). Although not officially defined in RFC 1122, both the 4-layer and 5-layer versions are considered valid.
* **Why Still Learn OSI?** Because it is less condensed and more rigid than TCP/IP, making it easier to grasp initial networking theory.
* **Encapsulation & De-encapsulation:** Works the exact same way as in the OSI model — each layer adds a header when sending (encapsulation) and removes it when receiving (de-encapsulation).

---

## OSI vs. TCP/IP Layer Mapping

| OSI Model | TCP/IP Model |
| :--- | :--- |
| Application, Presentation, Session | **Application** |
| Transport | **Transport** |
| Network | **Internet** |
| Data Link, Physical | **Network Interface** |

---

## The TCP/IP Protocol Suite

In practice, TCP/IP is a **suite of protocols** (sets of rules defining how network actions are carried out), named after its two core protocols:

* **TCP (Transmission Control Protocol):** Controls the flow of data between two endpoints.
* **IP (Internet Protocol):** Controls how packets are addressed and sent.

---

## TCP Three-Way Handshake

Because **TCP** is connection-based, a stable connection must be established before sending data:

1. **SYN (Client → Server):** The client sends a request containing the **SYN** (*synchronise*) bit to make initial contact and start the connection.
2. **SYN/ACK (Server → Client):** The server responds with a packet containing both the **SYN** bit and an **ACK** (*acknowledgement*) bit.
3. **ACK (Client → Server):** The client sends back a packet with only the **ACK** bit to confirm the connection is established.

* **Reliable Delivery:** Once the handshake completes, data can be transmitted reliably — any lost or corrupted data is re-sent, creating an effectively lossless connection.