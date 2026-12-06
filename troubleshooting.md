# Troubleshooting Notes

After the lab was working, I broke four things on purpose, one at a time, and tried to find each cause from the symptoms. All four were fixed and the lab was re-tested before I moved on to the next one.

---

## Fault 1: Wrong DNS record

**Symptom**
The browser could not open `http://www.company.local`, but `http://192.168.10.20` still opened the page.

**Diagnosis**
1. Pinged 192.168.10.20 and got replies, so the server and the network were fine.
2. Ran `nslookup www.company.local` on the client. It returned 192.168.10.99, which is not the web server.
3. Opened the record on the DNS server and found the wrong address.

**Root cause**
The A record for `www.company.local` pointed to 192.168.10.99 instead of 192.168.10.20.

![Fault 1](screenshots/fault1-dns-error.png)

---

## Fault 2: DHCP relay missing

**Symptom**
A client that renewed its address got a 169.254.x.x address and no default gateway.

**Diagnosis**
1. `ipconfig /all` on the client showed the 169.254 address, which means no DHCP server answered.
2. The DHCP server was still on and had its pool, so the problem was somewhere between the client and the server.
3. On R1, `show running-config interface fa0/1` had no `ip helper-address` line.

**Root cause**
`ip helper-address 192.168.10.50` was missing from R1's client-facing interface, so the router never forwarded the DHCP broadcast to the server.

![Fault 2](screenshots/fault2-dhcp-error.png)

---

## Fault 3: Wrong default gateway on a server

**Symptom**
Clients could not reach the web server, by ping or in the browser. The other servers worked normally.

**Diagnosis**
1. Only one server was affected, so the router and the clients were fine.
2. Pinged the web server from the DNS server, which is in the same network. That worked, so the cable and the IP address were fine.
3. Ran `ipconfig` on the web server. Its default gateway was 192.168.10.254, not R1's address.

**Root cause**
The web server's default gateway was set to 192.168.10.254. It received requests from the clients, but its replies went to a gateway that doesn't exist, so they never came back.

![Fault 3](screenshots/fault3-gateway-error.png)

---

## Fault 4: FTP service switched off

**Symptom**
`ping ftp.company.local` worked, but `ftp ftp.company.local` timed out.

**Diagnosis**
1. The ping worked, so DNS, routing and the server itself were fine.
2. Other services on the network still worked, so it was not a network problem.
3. Opened the Services tab on the FTP server and found the FTP service turned off.

**Root cause**
The FTP service on the server was set to Off.

![Fault 4](screenshots/fault4-ftp-error.png)

---

## The method I followed each time

1. Work out who is affected: one client, one server, or everything.
2. Note what still works, since that rules out a lot.
3. Test by IP address first, then by name, then the service itself.
4. Change one thing, then re-test.
