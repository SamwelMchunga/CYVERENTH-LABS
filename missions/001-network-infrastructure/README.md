
# Mission 001 — Network Infrastructure and Security Assessment

**Project:** CYVERENTH LABS  
**Date:** December 2, 2026  
**Status:** Completed  
**Author:** Samwel Mchunga

## 1. Objective

Establish an isolated virtual network, configure communication between two Linux systems, conduct a network security assessment, and investigate the security implications of unencrypted HTTP traffic.

## 2. Network Architecture

```mermaid
graph LR
    A["Kali Linux<br/>Security Workstation<br/>192.168.50.10/24"]
    B["VirtualBox Internal Network"]
    C["Linux Business Server<br/>192.168.50.20/24"]
    A --- B
    B --- C
```

| Component | Configuration |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Network name | VIGILANT-LAB |
| Network type | Internal Network |
| Subnet | 192.168.50.0/24 |
| Subnet mask | 255.255.255.0 |
| Default gateway | Not required for local communication |
| Security workstation | 192.168.50.10 |
| Business server | 192.168.50.20 |

## 3. Network Configuration

Configured persistent static IPv4 addresses using NetworkManager.

### Kali Linux

```bash
sudo nmcli con add type ethernet ifname eth0 con-name VIGILANT-LAB ipv4.method manual ipv4.addresses 192.168.50.10/24

sudo nmcli con up VIGILANT-LAB
```

### Linux Business Server

```bash
sudo nmcli con add type ethernet ifname enp0s3 con-name VIGILANT-LAB ipv4.method manual ipv4.addresses 192.168.50.20/24

sudo nmcli con up VIGILANT-LAB
```

### Connectivity Verification

```bash
ip -br addr
ip route
ping -c 4 192.168.50.20
```

**Result:** Four packets transmitted, four received, and 0% packet loss.

This demonstrated that devices on the same subnet can communicate directly without requiring a default gateway.

## 4. Initial Security Assessment

Performed a service discovery scan from the Kali Linux workstation.

```bash
sudo nmap -n -sV 192.168.50.20
```

**Initial findings:**

- Target host was reachable.
- All 1,000 commonly scanned TCP ports were closed.
- No accessible services were identified within the scan scope.

This result does not establish that the entire system is secure, because the scan did not cover every possible port or vulnerability.

## 5. Web Server Deployment

Created a basic HTTP service on the Linux business server.

```bash
mkdir -p ~/vigilant-website
cd ~/vigilant-website
echo "Welcome to Vigilant Industries" > index.html
python3 -m http.server 8000 --bind 192.168.50.20
```

Repeated the Nmap assessment after deploying the service.

### Findings

| Port | Protocol | State | Service |
|---|---|---|---|
| 8000 | TCP | Open | HTTP |

Nmap identified the service as SimpleHTTPServer 0.6 running Python 3.13.5.

This demonstrated how deploying a network service changes a system's exposed attack surface.

## 6. Network Traffic Analysis

Used tcpdump to capture HTTP traffic from the security workstation.

```bash
sudo tcpdump -i eth0 -nn -A 'tcp port 8000'
```

Accessed the test website from the Kali Linux browser.

### Observations

- HTTP response status: 200 OK.
- Server software information was visible.
- Source and destination IP addresses were visible.
- The website content was readable in plaintext.

The captured response contained:

```text
Welcome to Vigilant Industries
```

This demonstrated that HTTP does not provide confidentiality for transmitted application data.

## 7. Troubleshooting

| Issue | Resolution |
|---|---|
| Missing IPv4 configuration | Created persistent NetworkManager profiles |
| Nmap permission error | Executed Nmap with elevated privileges |
| Nmap DNS resolver crash | Disabled DNS resolution using the -n option |
| Wireshark application crash | Used tcpdump as an alternative |
| No traffic captured during local browsing | Generated traffic from the Kali workstation instead |

The underlying cause of the Wireshark crash remains unresolved.

## 8. Key Lessons

- Devices on the same subnet can communicate without a router.
- Network services increase a system's exposed attack surface.
- Port scanning helps identify accessible services.
- HTTP traffic can expose application data in plaintext.
- Alternative tools can maintain progress when primary tools fail.
- Security assessment results must be interpreted within their scope.

## 9. Next Mission

Implement HTTPS and compare encrypted traffic against the plaintext HTTP traffic observed in this experiment.

## 10. Research Scope

All experiments were performed against personally controlled virtual machines in an authorized laboratory environment.

AI assistance was used for guided learning, troubleshooting, and technical documentation.
