# 🛡️ SOC Cybersecurity Lab: Network Traffic Analysis

## 🧠 Objective
Simulate a **SOC (Security Operations Center) scenario** using Wireshark to monitor network traffic, detect anomalies, and respond to potential threats.  

This lab focuses on identifying suspicious patterns and understanding how alerts would be generated in a real-world SOC.

---

## 🛠️ Tools Used
- **Wireshark** – packet capture and analysis  
- **Debian Linux / Windows** – lab environment  
- **Oracle VirtualBox** – isolated network lab  
- **Filters & Alerts** – DNS, TCP, HTTP, suspicious IP detection  

---

## 🌐 Lab Environment
- **Lab Type:** Virtual network with two devices  
- **Activity:** Browsing + simulated attack traffic  
- **Capture Duration:** 5–10 minutes per session  
- **Purpose:** Detect anomalies, replicate SOC monitoring  

---

## 📡 Traffic Capture
1. Capture all network traffic in Wireshark.  
2. Filter by:
   - `dns` → observe suspicious queries  
   - `tcp` → check connection attempts  
   - `http` → inspect web requests  
3. Identify unusual IPs or abnormal traffic volumes  

---

## 🔍 Analysis

### 📌 Normal Traffic
- DNS queries resolving domain names  
- TCP handshakes establishing connections  
- HTTP/HTTPS requests to known domains  

### 📌 Suspicious Activity (SOC Simulation)
- Unknown IP addresses trying multiple ports  
- High number of SYN packets without completion (potential SYN scan)  
- Suspicious domains or malformed packets  

---

## 🚨 SOC-Level Findings
| Type              | Observation                                           | SOC Action                |
|------------------|-------------------------------------------------------|---------------------------|
| DNS Query         | Normal domain resolution                              | Monitor & log             |
| TCP SYN Flood     | 10+ SYN requests to one host                          | Flag as potential DoS     |
| HTTP Request      | Requests to unknown/malicious domain                  | Alert SOC analyst         |
| Unusual IP        | External IP not recognized on network                 | Investigate immediately   |

---

## 📸 Screenshots
  <img width="1099" height="589" alt="image" src="https://github.com/user-attachments/assets/ef2e523b-ed3f-4c07-92f8-d4cec144606f" />
     <img width="1365" height="720" alt="image" src="https://github.com/user-attachments/assets/b424de9f-3601-4a38-994b-5c23805f943d" />

<img width="1365" height="720" alt="image" src="https://github.com/user-attachments/assets/fa947cbc-c6b1-49d4-80ee-b4a8c15908c4" />


---

## 📈 SOC Workflow Applied
1. **Monitor** – capture traffic in real-time  
2. **Detect** – apply filters and identify anomalies  
3. **Analyze** – inspect packets and IPs  
4. **Respond** – log alerts, create a report for SOC  

---

## 🎯 Next Steps (SOC Growth)
- Add **Snort or Suricata** to simulate IDS alerts  
- Monitor real-time traffic over multiple subnets  
- Document anomalies and generate weekly SOC reports  
- Simulate malware traffic for threat detection exercises  

---

## ⚡ Skills Gained
- Packet capture and inspection  
- Realistic SOC workflow simulation  
- Threat detection techniques  
- Incident response basics  
