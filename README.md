# 🛡️ Wireshark Color Filtering Rules

A beginner-friendly collection of 67+ Wireshark color filtering rules for detecting network attacks, credential theft, and security vulnerabilities.

> **⚠️ Only capture traffic on networks you own or have written permission to monitor.** Unauthorized packet sniffing is illegal.

**Platform:** Wireshark 4.6.2 on Kali Linux

---

## 📂 Contents

- [Nmap Detection Rules](Nmap%20Detection%20Rules)
- [ARP Poisoning Detection](ARP%20Poisoning%20Detection)
- [ICMP Tunnelling Detection](ICMP%20Tunnelling%20Detection)
- [DNS Tunnelling Detection](DNS%20Tunnelling%20Detection)
- [Host Identification Rules](Host%20Identification%20Rules)
- [FTP Credential Detection](FTP%20Credential%20Detection)
- [HTTPS TLS Analysis](HTTPS%20TLS%20Analysis)
- [Generating Firewall Rules](Generating%20Firewall%20Rules)

---

## 🎨 Color Legend

🔴 **Red** = CRITICAL (Attack in progress)

🟠 **Orange** = HIGH (Security issue)

🟡 **Yellow** = MEDIUM (Monitoring)

🟢 **Green** = INFO (Normal/Success)

🔵 **Blue** = INFO (Services)

🟣 **Purple** = INFO (Windows)

💜 **Magenta** = CRITICAL (Data exfiltration)

🩷 **Pink** = INFO (Normal ICMP)

---

## 🚀 Quick Start

**Essential attack detection filters:**

**Nmap Scan:**
```
tcp.flags.syn==1 and tcp.flags.ack==0
```

**ARP Spoofing:**
```
arp.duplicate-address-detected
```

**ICMP Tunnelling:**
```
data.len > 64 and icmp
```

**DNS Tunnelling:**
```
dns.qry.name.len > 15 and !mdns
```

**FTP Bruteforce:**
```
ftp.response.code == 530
```

**Outdated TLS:**
```
tls.record.version == 0x0301
```

**Credential Hunting:**
```
ftp.request.command == "PASS" or http.authorization
```

---

## 🔧 Installation

**Filter file location:**
```
~/.config/wireshark/colorfilters
```

**Install all filters:**
```bash
~/add-wireshark-filters.sh
~/add-ftp-filters.sh
~/add-https-filters.sh
~/add-credential-filters.sh
```

**Restart Wireshark:**
```bash
killall wireshark && wireshark &
```

---

## 📊 Usage Workflow

**1. Detection** — Open Wireshark, start capture, watch for colored packets

**2. Investigation** — Apply specific filter, count packets, check source/destination

**3. Response** — Select attacker packet → Tools → Firewall ACL Rules → Copy and implement

**4. Documentation** — Screenshot evidence, export packets, write incident report

---

## 📚 Total Rules

- Nmap Detection: 3 rules
- ARP Detection: 5 rules
- ICMP Detection: 2 rules
- DNS Detection: 3 rules
- DHCP Detection: 3 rules
- NetBIOS Detection: 1 rule
- Kerberos Detection: 2 rules
- FTP Detection: 17 rules
- TLS Detection: 15 rules
- HTTP Detection: 5 rules
- General Monitoring: 11 rules

**Total: 67+ color filtering rules**

---

## ⚖️ Legal Reminder

✅ Your own network · ✅ With written permission · ✅ Lab/test environments

❌ Other people's networks · ❌ Public networks without permission · ❌ Anything with malicious intent

---

## 🤝 Contributing

Found a mistake or want to add a filter? Open a PR!

## 📄 License

MIT License — feel free to use and share.
