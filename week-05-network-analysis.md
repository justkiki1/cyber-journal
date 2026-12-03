# Week 5: Network analysis with Wireshark and tcpdump

## What I did
- Finished the free Centri course **Introduction to Network Analysis** and earned the certificate ([view certificate](certificates/centri-network-analysis-certificate.png)).
- Opened packet capture files (PCAPs) in **Wireshark** and answered the course activity questions.
- Installed **tcpdump** on my Windows laptop using WSL (Ubuntu inside Windows) and practised the same questions from the command line.
- Investigated a capture of an **ARP poisoning (man-in-the-middle) attack**.

## What I learned

### Wireshark
- A display filter shows only the packets I care about:

| Filter | What it shows |
|---|---|
| `dns` | DNS lookups (which websites a computer asked for) |
| `http` | Unencrypted web traffic |
| `tcp.port == 8081` | One port only |
| `tcp.flags.syn == 1 && tcp.flags.ack == 1` | The server's reply in a TCP handshake |
| `ip.ttl == 38` | Packets with a certain TTL value |
| `arp.opcode == 2` | ARP replies |

- **Follow TCP Stream** (right-click a packet) shows a whole conversation as readable text. With it I could read web pages, FTP commands and even a command shell.
- **Statistics > Endpoints** shows which IP address sent the most data.
- The **Time** column shows my laptop's local time by default. To match the capture's own clock I switch to UTC: View > Time Display Format > UTC Time of Day.

### tcpdump
tcpdump does the same job as Wireshark, but in the terminal. The commands I used most:

```
tcpdump -nr capture.pcap                       # read a capture file, show plain IP addresses
tcpdump -nr capture.pcap udp | wc -l           # count UDP packets (one line = one packet)
tcpdump -nAr capture.pcap 'port 21'            # show the text inside FTP packets
tcpdump -nner capture.pcap arp                 # show MAC addresses in ARP packets
tcpdump -nr capture.pcap 'ip[8] == 38' | wc -l # count packets with TTL 38
```

- `-r` reads a file, `-n` turns off name lookups, `-A` prints the packet text, `-e` shows MAC addresses.
- `| grep` searches the output and `| wc -l` counts the lines.

## Investigation: ARP poisoning
The capture had 1,103 packets, and 662 of them were ARP. That was the first red flag, because a normal network does not need that much ARP.

What I did:
1. **Counted ARP requests by MAC address.** One machine sent 510 requests, which means it was scanning the whole network.
2. **Looked at ARP replies from that machine.** It kept telling the server "I am the other host", and telling the other host "I am the server". One MAC address was claiming two IP addresses.
3. **Followed the FTP traffic** between the two victims. Because of the poisoning, the traffic went through the attacker first. The proof is that the same file shows up twice in the capture: once sent to the attacker, and once forwarded on to the real destination.
4. **Read the FTP session in plain text.** The file that was downloaded held employee details, including SSH usernames and passwords. The attacker did not need to break SSH encryption, because the passwords were sitting in a file sent over FTP.

### How to defend against this
- Use encrypted protocols (SFTP or SSH instead of FTP), so intercepted traffic cannot be read.
- Never keep passwords in spreadsheets or plain-text files.
- Watch for one MAC address claiming more than one IP, or a flood of ARP replies. Wireshark often flags this as a duplicate IP address.

## What I found hard
- Setting up tcpdump: `apt install tcpdump` said "Unable to locate package" until I enabled the Ubuntu "universe" repository with `sudo add-apt-repository universe`.
- Typos in the terminal give confusing errors. `add-apt-respository` (extra "s") just said "command not found".
- Finding my Windows files from Ubuntu. They live under `/mnt/c/`, so my Desktop is `/mnt/c/Users/hp/Desktop`.
- Time zones: the same packet showed a different time on my laptop than in the capture, because Lagos is UTC+1.

## Next week
- Next Centri pathway course (2 of 6 done).
- Phishing email analysis practice.
