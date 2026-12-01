## OSI Model Overview

* **Definition:** The **Open Systems Interconnection (OSI)** model is a standardized 7-layer theoretical framework for explaining how computer networking works.
* **Real-World Context:** Modern networking is practically based on the more compact **TCP/IP model**, though the OSI model is easier for learning core concepts.
* **Mnemonic (Layers 7 to 1):** **A**nxious **P**ale **S**hakespeare **T**reated **N**ervous **D**runks **P**atiently.

---

## The 7 Layers (Top to Bottom)

| Layer | Name | Primary Function | Key Details |
| :--- | :--- | :--- | :--- |
| **7** | **Application** | Provides networking options and interfaces directly to running programs. | Works almost exclusively with applications to initiate data transmission. |
| **6** | **Presentation** | Translates app data into a standardized format the receiver can understand. | Handles **encryption**, **compression**, and other data transformations. |
| **5** | **Session** | Establishes, maintains, and synchronizes a unique connection with the remote host. | Returns an error if a connection fails; keeps simultaneous requests separate (e.g., multiple browser tabs). |
| **4** | **Transport** | Selects the transmission protocol (**TCP** or **UDP**) and breaks data into smaller pieces. | Splits data into **segments** (TCP) or **datagrams** (UDP) for transmission. |
| **3** | **Network** | Locates the destination and determines the best route across networks. | Uses software-controlled **logical addressing** (IP addresses, commonly IPv4 like `192.168.1.1`) to sort and categorize networks. |
| **2** | **Data Link** | Adds physical addressing, formats data for transmission, and checks for errors. | Adds the receiving endpoint's **MAC address** to the packet; inspects incoming data for Layer 1 corruption. |
| **1** | **Physical** | Handles the physical hardware and transmission of electrical pulses. | Converts binary data into signals to send, and incoming signals back into binary. |

---

## Key Details to Remember

### Layer 4: TCP vs. UDP

| Feature | TCP (Transmission Control Protocol) | UDP (User Datagram Protocol) |
| :--- | :--- | :--- |
| **Connection** | Connection-based (maintained throughout the request) | Connectionless (sends packets without waiting) |
| **Reliability** | High — controls speed and resends lost data | Low — drops packets if the receiver cannot keep up |
| **Data Unit** | Segments | Datagrams |
| **Best Used For** | Accuracy prioritized over speed (file transfers, loading webpages) | Speed prioritized over accuracy (video streaming, live calls) |

### Layer 2: Physical (MAC) Addressing
* Every network-enabled device has a **Network Interface Card (NIC)** with a unique **MAC (Media Access Control)** address.
* MAC addresses are burned into the hardware by the manufacturer and cannot be permanently changed, though they **can be spoofed**.
* While IP addresses handle routing across networks, the physical MAC address identifies the exact endpoint for delivery.