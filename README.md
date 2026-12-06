# Network Server Services Lab (Cisco Packet Tracer)

I built this lab to see how the everyday services of a small company network fit together. There are five servers, each running one service: DHCP, DNS, web, FTP and email. A router connects them to a separate client network, and the clients reach every service by name.

The idea behind the lab is that a user only types a name. DHCP gives the client its address and the DNS server's address, DNS turns the name into an IP address, and the service itself answers. Opening one web page by name uses all three.

![Topology](screenshots/topology.png)

## Devices used

- 1 Cisco 2811 router (R1)
- 2 Cisco 2960 switches (SW-SRV for the servers, SW-CLI for the clients)
- 5 servers: DNS, Web, FTP, Mail and DHCP
- 2 PCs and 1 laptop as clients

## Network layout

| Network | Subnet | Gateway (R1) |
|---|---|---|
| Servers | 192.168.10.0/24 | 192.168.10.1 |
| Clients | 192.168.20.0/24 | 192.168.20.1 |

| Server | IP address | Service | Name |
|---|---|---|---|
| DNS-Server | 192.168.10.10 | DNS | dns.company.local |
| Web-Server | 192.168.10.20 | HTTP | www.company.local |
| FTP-Server | 192.168.10.30 | FTP | ftp.company.local |
| Mail-Server | 192.168.10.40 | SMTP and POP3 | mail.company.local |
| DHCP-Server | 192.168.10.50 | DHCP | none |

The servers use fixed addresses. The clients get theirs from DHCP, in the range starting at 192.168.20.20.

## What I set up

**Router**
- Two interfaces, one for each network, each acting as the default gateway
- DHCP relay (`ip helper-address`) on the client side, so DHCP requests reach the server in the other network

**DHCP**
- One pool for the client network, handing out the gateway and the DNS server address
- The pool starts at .20, so the gateway address is never given to a client

**DNS**
- A records for the DNS, web, FTP and mail servers

**Web**
- A custom page served over HTTP

**FTP**
- Two users with different permissions: an admin who can upload, download and delete, and a staff user who can only list and download

**Email**
- A mail domain with two users, sending and receiving through SMTP and POP3

## What I tested

| Test | Result |
|---|---|
| Each client gets an address, gateway and DNS server by DHCP | Works |
| Clients ping all five servers | Works |
| `nslookup` and ping by name | Works |
| Web page opens by name from every client | Works |
| FTP upload and download as admin | Works |
| FTP upload as staff | Denied, as intended |
| Email sent and received between two users, with a reply | Works |
| `tracert` to a server shows one router hop | Works |

Screenshots for each test are in the `screenshots` folder. The servers have no command-line config, so I added screenshots of each service page instead.

## Troubleshooting practice

I broke four things on purpose and wrote down how I found each one. All four were fixed and the lab re-tested afterward.

1. A wrong DNS record
2. A missing DHCP relay
3. A wrong default gateway on a server
4. The FTP service switched off

Full write-up: [troubleshooting.md](troubleshooting.md)

## What I learned

- Testing by IP address first and then by name quickly shows whether a problem is in the network or in DNS.
- A server with a wrong gateway can still be pinged from its own network, so a device in the same subnet is a good way to tell the two cases apart.
- DHCP relay is easy to forget, and the symptom is a 169.254 address on the client.
- The email app is picky about the address format, and it took some trial and error to get working.

## Limits of this lab

- FTP and POP3 send passwords in plain text. Real networks use encrypted versions such as SFTP and POP3 over TLS.
- Packet Tracer's servers are simplified, so features like mailbox storage and DNS zones are basic.
- The servers sit in one flat network with no ACLs. In a real office I would restrict which ports clients can reach.

## Ideas for next steps

- An ACL on R1 that lets clients reach only the service ports they need
- An alias (CNAME) record, for example `intranet` pointing to the web server
- A syslog or NTP server
- VLANs for the client and server networks

## Files in this repo

- `server-services-lab.pkt`: the Packet Tracer file
- `configs/R1.txt`: the router's running config
- `screenshots/`: topology, test results, service pages and fault screenshots
- `troubleshooting.md`: the four faults and how I diagnosed them
