# 📄 Wireshark Packet Capture Report

## 1. Objective
To capture live network packets using Wireshark and identify at least three different protocols and their traffic characteristics.

---

## 2. Tools Used
- **Wireshark** (Free, open-source network protocol analyzer)  
- Operating System: *(Specify – e.g., Windows 10, Ubuntu 22.04, etc.)*

---

## 3. Steps Followed

1. **Installed Wireshark** from the official website.
2. **Launched Wireshark** and selected the **active network interface** (e.g., Ethernet, Wi-Fi).
3. Started packet capture by clicking the **blue shark fin icon**.
4. Generated traffic by:
   - Browsing to `https://www.example.com`
   - Pinging `8.8.8.8` from the terminal/command prompt
5. Captured traffic for **~1 minute**.
6. Applied filters to view specific protocols:
   - `http` (HTTP traffic)
   - `dns` (DNS queries/responses)
   - `tcp` (TCP segments)
7. Stopped the capture and saved it as `network_capture.pcap`.

---

## 4. Protocols Identified

| Protocol | Description                                                    | Example Packet Details                           |
|----------|----------------------------------------------------------------|--------------------------------------------------|
| **DNS**  | Resolves domain names to IP addresses                          | Query: `example.com` → Response: `93.184.216.34` |
| **HTTP** | Used for web communication (unsecured)                         | GET request to `/` from browser                  |
| **TCP**  | Transmission Control Protocol – ensures reliable data transfer | Src Port: 49502, Dst Port: 443 (HTTPS)           |

---

## 5. Observations

- **DNS packets** were seen at the start, resolving domain names before HTTP/TCP connections.
- **HTTP requests** showed plain-text headers when connecting to non-HTTPS sites.
- **TCP packets** handled most of the underlying connections, including HTTPS (TCP port 443).

---

## 6. Conclusion

The Wireshark capture successfully recorded live network activity, revealing a sequence of DNS resolution, HTTP requests, and TCP-based data exchange. This demonstrates how multiple protocols interact during typical internet usage.

---

**Deliverables:**
- `.pcap` file: `network_capture.pcap` (Contains ~1 min capture)
- This short report summarizing identified protocols and findings.
