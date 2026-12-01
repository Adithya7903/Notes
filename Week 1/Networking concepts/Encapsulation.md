## Encapsulation & De-encapsulation

* **Encapsulation (Sending):** As data travels down the OSI model (Layers 7 → 1), each layer prepends a **header** containing layer-specific information (such as protocol details at Layer 4 or source and destination IP addresses at Layer 3).
* **Data Link Trailer:** Uniquely, Layer 2 also appends a **trailer** to the end of the transmission. It checks for data corruption during transit and adds security by making tampering detectable (modifying intercepted data breaks the trailer).
* **De-encapsulation (Receiving):** The receiving device reverses the process (Layers 1 → 7), stripping off each layer's header and trailer as the data moves up to the Application layer.

---

## Encapsulation Stages & Data Naming

| Stage | OSI Layer | Added Information | Data Name |
| :--- | :--- | :--- | :--- |
| **Stage 1** | **Layer 7 (Application)** | L7 Header | **Data** |
| **Stage 2** | **Layer 6 (Presentation)** | L6 Header | **Data** |
| **Stage 3** | **Layer 5 (Session)** | L5 Header | **Data** |
| **Stage 4** | **Layer 4 (Transport)** | L4 Header *(protocol details)* | **Segments** (TCP) / **Datagrams** (UDP) |
| **Stage 5** | **Layer 3 (Network)** | L3 Header *(source & destination IPs)* | **Packets** |
| **Stage 6** | **Layer 2 (Data Link)** | L2 Header & L2 Trailer *(integrity check)* | **Frames** |
| **Stage 7** | **Layer 1 (Physical)** | Transmitted across the network | **Data Stream (Bits)** |

---

## Why Standardization Matters

* Every network-capable computer conceptually runs through the same encapsulation and de-encapsulation workflow.
* Following a **standardized transmission method** ensures universal compatibility—any reachable device can send and understand requests regardless of manufacturer, operating system, or hardware differences.