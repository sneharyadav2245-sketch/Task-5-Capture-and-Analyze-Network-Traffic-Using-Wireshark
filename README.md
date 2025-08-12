# 🛡️ Task 5-  Wireshark Protocol Capture & Analysis

### 🧪 Objective
Capture live network traffic using Wireshark, identify different protocols, and summarize key findings.

---

### ✅ Task Steps

1. **Installed Wireshark**  
   - Downloaded and installed the latest Wireshark version on **Windows 10**.

2. **Started Capture on Active Interface**  
   - Selected the active network interface (`Wi-Fi`) in Wireshark.

3. **Generated Traffic**  
   - Visited `example.com`, `openai.com`, and pinged `8.8.8.8` to create traffic.

4. **Captured for 1 Minute**  
   - Allowed Wireshark to collect packets for ~60 seconds.

5. **Filtered Packets by Protocol**  
   - Applied filters to isolate specific protocols:  
     - `dns`  
     - `tcp`  
     - `http`

6. **Identified 3+ Protocols**  
   - Observed **DNS**, **TCP**, **HTTP**, and some **ICMP** packets.

7. **Exported Capture File**  
   - Saved the capture as `wireshark_task5_capture.pcap`.

8. **Analyzed Packets**  
   - Noted important details such as DNS queries, TCP handshakes, and HTTP requests.

---

### 📊 Protocol Summary

| Protocol | Description | Example |
|----------|-------------|---------|
| **DNS**  | Resolves domain names to IP addresses | Query: `openai.com` → Response: `104.18.12.123` |
| **TCP**  | Establishes reliable connections | TCP 3-way handshake with `example.com` |
| **HTTP** | Transfers website content (unsecured) | GET request for `/` page |
| **ICMP** | Network diagnostics (ping) | Echo request to `8.8.8.8` and reply received |

---

### 📁 Files Included
- `wireshark_task5_capture.pcap` – Wireshark packet capture file.  
- `README.md` – This documentation file.

---

### 🧠 Key Learnings
- Learned how to use Wireshark for live traffic monitoring.  
- Understood how DNS, TCP, and HTTP work together in a typical browsing session.  
- Observed ICMP usage during network diagnostics (ping).  
- Improved skills in filtering and analyzing captured network data.


Improved skills in filtering and analyzing captured network data.
