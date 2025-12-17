# 07 — Networking & OSI Model (Interview Bank)

This file covers networking fundamentals, the OSI model, tools, and real-world troubleshooting scenarios.  
It includes OSI + Network Tips content integrated from your GitHub Study Guide, in full Q&A Markdown format.

---

## OSI Model Fundamentals

### Q1. What is the OSI model and why is it useful?
**Answer:**  
The OSI (Open Systems Interconnection) model is a conceptual framework that divides network communication into layers.

It is useful because it:
- Standardizes how we reason about networking
- Enables structured troubleshooting
- Helps isolate failures by layer instead of guessing

---

### Q2. What are the OSI layers?
**Answer:**  
1. **Layer 1 – Physical** (cables, signals)  
2. **Layer 2 – Data Link** (MAC, switching)  
3. **Layer 3 – Network** (IP, routing)  
4. **Layer 4 – Transport** (TCP/UDP)  
5. **Layer 5 – Session**  
6. **Layer 6 – Presentation**  
7. **Layer 7 – Application**  

In practice, layers 5–7 are often grouped together.

---

### Q3. Explain OSI Layers 5, 6, and 7.
**Answer:**  
- **Layer 7 (Application):** User-facing protocols (HTTP, FTP, DNS, SMTP)  
- **Layer 6 (Presentation):** Encryption, compression, encoding (TLS)  
- **Layer 5 (Session):** Session establishment and teardown  

---

## Networking Tools by OSI Layer

### Q4. Map common networking tools to OSI layers.
**Answer:**  
- **Layer 2:** `ip link`, `ethtool`  
- **Layer 3:** `ping`, `traceroute`, `ip route`  
- **Layer 4:** `ss`, `netstat`, `hping3`  
- **Layer 7:** `curl`, `dig`, `wget`  

Interviewers expect troubleshooting to follow layers bottom-up.

---

## TCP / UDP Fundamentals

### Q5. Explain the TCP three-way handshake.
**Answer:**  
1. Client sends **SYN**  
2. Server responds with **SYN-ACK**  
3. Client replies with **ACK**  

This establishes a reliable connection.

---

### Q6. TCP vs UDP — when do you use each?
**Answer:**  
**TCP:** reliable, ordered, congestion-controlled. Examples: HTTP/HTTPS, SSH, SMTP, FTP.  

**UDP:** connectionless, low latency. Examples: DNS, VoIP, streaming, VPN tunneling, games.

---

### Q7. What causes high latency without packet loss?
**Answer:**  
- TCP retransmissions  
- DNS resolution delays  
- TLS handshake overhead  
- Congestion / bufferbloat  
- Load balancer saturation  

Latency problems often occur upstream, not locally.

---

## IP, Routing, and CIDR

### Q8. What is a default gateway?
**Answer:**  
A default gateway is the route used to reach external networks. Without it, hosts can communicate only within their local subnet.

---

### Q9. What is CIDR and why is it important?
**Answer:**  
CIDR (Classless Inter-Domain Routing) defines IP ranges using prefixes (e.g., `/24`, `/26`). It enables efficient IP allocation, subnetting, and smaller routing tables.

---

### Q10. Explain subnetting at a practical level.
**Answer:**  
Subnetting divides a network into smaller segments to reduce broadcast traffic, improve security, and control IP allocation.

Example: `10.0.0.0/24` can be split into two `/25` networks.

---

### Q11. What is MTU and why does it matter?
**Answer:**  
MTU (Maximum Transmission Unit) is the largest packet size a link supports. Incorrect MTU can cause fragmentation, blackhole connections, or slow/broken TCP sessions.

---

## DNS Fundamentals

### Q12. How does DNS resolution work at a high level?
**Answer:**  
1. Client queries a resolver  
2. Resolver queries root servers  
3. Root directs to TLD servers  
4. TLD directs to authoritative server  
5. IP address is returned and cached (TTL)  

---

### Q13. What DNS record types should you know?
**Answer:**  
- **A / AAAA:** IPv4 / IPv6  
- **MX:** Mail servers  
- **TXT:** Metadata / verification  
- **NS:** Name servers  
- **SOA:** Zone authority  
- **SRV:** Service discovery  
- **PTR:** Reverse DNS  

---

### Q14. What DNS server types exist?
**Answer:**  
- Root servers  
- TLD servers  
- Authoritative servers  
- Recursive resolvers  

---

### Q15. Explain (at a high level) what happens when you type a URL and press Enter.
**Answer:**  
DNS resolution via resolver → root → TLD → authoritative, then the client connects to the resolved IP and requests content. Resolvers cache results according to TTL.

---

## Firewalls, Security & Traffic Control

### Q16. What is NAT and why is it used?
**Answer:**  
NAT (Network Address Translation) maps private IPs to public IPs to conserve IPv4 addresses and enable outbound internet access from private networks.

---

### Q17. What is an ACL?
**Answer:**  
An ACL (Access Control List) allows or denies traffic based on criteria such as source/destination IP, ports, and protocol. AWS Security Groups and NACLs are ACL-style controls.

---

### Q18. Network Firewall vs WAF — what’s the difference?
**Answer:**  
- **Network Firewall:** filters traffic at L3/L4 (IP/port/protocol)  
- **WAF:** protects web apps at L7 (HTTP/S), blocking threats like SQLi/XSS  

---

### Q19. What is IPsec used for?
**Answer:**  
IPsec is a protocol suite for encrypted and authenticated IP traffic, commonly used for VPNs.

---

## Load Balancing

### Q20. What types of load balancers exist and what layers do they operate on?
**Answer:**  
- **Layer 4:** Network load balancers (TCP/UDP)  
- **Layer 7:** Application load balancers (HTTP routing)  
- **Gateway LB:** Traffic inspection / security (L3/L4)  

---

### Q21. Common load-balancing algorithms?
**Answer:**  
- Round-robin  
- Least connections  
- IP hash  
- Weighted routing  

---

### Q22. What is the difference between Layer 4 and Layer 7 load balancing?
**Answer:**  
- Layer 4 routes based on IP/port and is fast/simple.  
- Layer 7 routes based on application data (host/path/headers) and is more flexible but adds complexity and failure modes.

---

## Traffic Models

### Q23. Define unicast, multicast, broadcast, and anycast.
**Answer:**  
- **Unicast:** one-to-one  
- **Multicast:** one-to-many group  
- **Broadcast:** one-to-all on subnet  
- **Anycast:** one-to-nearest endpoint  

Anycast is commonly used for DNS and CDNs.

---

## TLS & HTTP

### Q24. SSL vs TLS and certificate chains.
**Answer:**  
TLS is the modern successor to SSL. Certificate chains typically include a root CA, intermediate CA, and server certificate.

---

### Q25. How do HTTP status code classes map to outcomes?
**Answer:**  
- 1xx informational  
- 2xx success  
- 3xx redirects  
- 4xx client errors  
- 5xx server errors  

---

## Internet Routing

### Q26. What is BGP?
**Answer:**  
BGP (Border Gateway Protocol) exchanges routing information between autonomous systems and enables global internet routing. It prioritizes policy and reachability, not shortest path.

---

## Troubleshooting & Tools

### Q27. What are traceroute, mtr, and hping3 used for?
**Answer:**  
- `traceroute`: path/hops and per-hop latency  
- `mtr`: combines ping and traceroute, highlights loss/latency patterns  
- `hping3`: TCP-level probing (port reachability, loss/latency)  

---

### Q28. What is iperf used for?
**Answer:**  
`iperf` measures network throughput between two hosts.  
Server:
```bash
iperf -s
```
Client:
```bash
iperf -c <host>
```

---

### Q29. What tools do you use for DNS debugging?
**Answer:**  
- `dig`  
- `dig +trace`  
- `dig -x`  
- `getent hosts`  

---

## Reference Topics (Common Interview Add-ons)

### Q30. What are DHCP and ARP?
**Answer:**  
- **DHCP** assigns IP configuration dynamically.  
- **ARP** resolves IPv4 addresses to MAC addresses on local networks.

---

### Q31. What DNS servers are involved in internet resolution?
**Answer:**  
At a high level: root servers → TLD servers → authoritative servers. A recursive resolver performs queries on behalf of the client and caches results based on TTL.

---

### Q32. What are common ports you should know?
**Answer:**  
Examples:
- FTP: 21  
- SSH: 22  
- SMTP: 25  
- HTTP/HTTPS: 80/443  
- SQL Server: 1433  
- Oracle: 1521  
- PostgreSQL: 5432  
- MySQL: 3306  

---
