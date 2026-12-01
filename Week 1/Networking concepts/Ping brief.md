## The `ping` Command Overview

* **Purpose:** Tests whether a network connection to a remote resource (a website on the internet or a local device on your network) is reachable and properly configured.
* **Protocol:** Uses **ICMP** (*Internet Control Message Protocol*), a protocol within the TCP/IP suite.
* **Model Layer:** Operates at the **Network layer (Layer 3)** of the OSI model and the **Internet layer** of the TCP/IP model.
* **Secondary Use:** Resolves and returns the **IP address** of the server hosting a requested domain/URL.
* **Ubiquity:** Built into virtually all network-enabled devices — supported out of the box on all major operating systems and most embedded devices.

---

## Basic Syntax & Documentation

* **Syntax:** `ping <target>` *(e.g., `ping google.com` or `ping 192.168.1.1`)*
* **Manual Page (Linux):** Run `man ping` to view full documentation and available options.
* **Linux Default Behavior:** Runs continuously until manually stopped with `Ctrl + C` (unless limited with `-c`).

---

## Important `ping` Switches (Linux)

| Switch | Function | Example |
| :--- | :--- | :--- |
| **`-c <count>`** | Stops after sending a specified number of ICMP echo requests. | `ping -c 4 google.com` |
| **`-4` / `-6`** | Forces `ping` to use **IPv4** or **IPv6** only. | `ping -4 google.com` |
| **`-i <seconds>`** | Sets the wait interval between sending each packet (default is `1` second). | `ping -i 2 192.168.1.1` |
| **`-s <bytes>`** | Sets the payload size in bytes (default is `56` bytes, plus an 8-byte ICMP header = 64 bytes). | `ping -s 128 google.com` |
| **`-t <ttl>`** | Sets the IP **Time to Live (TTL)** value (max hops before the packet is dropped). | `ping -t 64 google.com` |
| **`-W <seconds>`** | Sets the timeout to wait for each reply, in seconds. | `ping -W 2 192.168.1.1` |
| **`-q`** | **Quiet mode** — hides individual packet lines and prints only the start and summary statistics. | `ping -c 5 -q google.com` |
| **`-f`** | **Flood ping** — sends packets as rapidly as possible for stress testing *(requires root/`sudo`)*. | `sudo ping -f 192.168.1.1` |