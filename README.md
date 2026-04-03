# Network Scanning using Nmap

## Objective
To identify active devices, open ports, services, and operating systems in a local network using Nmap.

---

## Tools Used
- Kali Linux
- Nmap

---

## Network Information
- IP Address: 192.168.243.207
- Network Range: 192.168.243.0/24

---

## Step 1: Identify Network Range

Command:
ip a

Screenshot:
![IP Address](screenshots/IP_Address.png)

---

## Step 2: Host Discovery

Command:
nmap -sn 192.168.243.0/24

Screenshot:
![Host Discovery](screenshots/Host_Discovery.png)

Result:
- 192.168.243.33
- 192.168.243.237
- 192.168.243.207

---

## Step 3: Port Scanning

### Device: 192.168.243.33

Command:
nmap 192.168.243.33

Screenshot:
![Port Scan 33](screenshots/PortScan_33.png)

Result:
- Port 53 OPEN (DNS)

---

### Device: 192.168.243.237

Command:
nmap 192.168.243.237

Screenshot:
![Port Scan 237](screenshots/PortScan_237.png)

Result:
- All ports FILTERED

---

### Device: 192.168.243.207

Command:
nmap 192.168.243.207

Screenshot:
![Port Scan 207](screenshots/PortScan_207.png)

Result:
- All ports CLOSED

---

## 🔍 Step 4: Service Detection

### 192.168.243.33

Command:
nmap -sV 192.168.243.33

Screenshot:
![Service 33](screenshots/ServiceScan_33.png)

Result:
- dnsmasq 2.51

---

### 192.168.243.237

Command:
nmap -sV 192.168.243.237

Screenshot:
![Service 237](screenshots/ServiceScan_237.png)

Result:
- No services detected (filtered)

---

### 192.168.243.207

Command:
nmap -sV 192.168.243.207

Screenshot:
![Service 207](screenshots/ServiceScan_207.png)

Result:
- No services running

---

## Step 5: OS Detection

### 192.168.243.33

Command:
sudo nmap -O 192.168.243.33

Screenshot:
![OS 33](screenshots/OS_Scan_33.png)

Result:
- Android 10–12

---

### 192.168.243.237

Command:
sudo nmap -O 192.168.243.237

Screenshot:
![OS 237](screenshots/OS_Scan_237.png)

Result:
- OS not identified

---

### 192.168.243.207

Command:
sudo nmap -O 192.168.243.207

Screenshot:
![OS 207](screenshots/OS_Scan_207.png)

Result:
- OS not identified

---

##  Final Summary

| IP Address        | Ports Status | Service        | OS          | Security Level |
|------------------|-------------|---------------|-------------|---------------|
| 192.168.243.33   | Open        | DNS (dnsmasq) | Android     | Medium        |
| 192.168.243.237  | Filtered    | None          | Unknown     | High          |
| 192.168.243.207  | Closed      | None          | Unknown     | High          |

---

##  Conclusion

This project demonstrates how to perform network scanning using Nmap. It helps identify active devices, analyze open ports, detect services, and evaluate security levels in a network.
