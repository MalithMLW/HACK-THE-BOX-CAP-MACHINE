# Hack The Box – Cap

## Professional Technical Write-up: Network Enumeration, PCAP Analysis, and Privilege Escalation

**Platform:** Hack The Box  
**Machine:** Cap  
**Operating System:** Linux  
**Difficulty:** Easy  
**Testing Window:** December 9–10, 2026  
**Attacking System:** Kali Linux  
**Target:** `<TARGET_IP>`

## 1. Executive Summary

I completed the Hack The Box Cap machine in an authorized lab environment. I identified the exposed FTP, SSH, and HTTP services, reviewed the web dashboard, and downloaded a short packet capture for analysis. In Wireshark, I found FTP authentication traffic containing the `nathan` username and its password in readable form. I then established an SSH session as `nathan` and inspected the machine for local privilege escalation paths. I found that `/usr/bin/python3.8` had the `cap_setuid` capability, which allowed me to change the process user ID to `0` and obtain a root shell.

The main stages were network enumeration, dashboard inspection, packet analysis, SSH access, and privilege escalation. Each stage gave me information needed for the next step.

## 2. Scope and Environment

All testing was performed against the authorized Hack The Box Cap lab machine.

| Item | Value |
|---|---|
| Target | Hack The Box – Cap |
| Target operating system | Linux |
| Attacking system | Kali Linux |
| Network access | Hack The Box VPN |
| Main tools | OpenVPN, `ping`, RustScan, Nmap service detection, Firefox, Wireshark, SSH, `getcap`, Python 3.8 |

The target address changed after I restarted the machine. I used the active address assigned by Hack The Box for each connection.

## 3. Technical Walkthrough

### 3.1 Connecting to the Hack The Box VPN

Before scanning the target, I needed to connect Kali to the Hack The Box lab network. The target used a private address, so I needed the HTB VPN route to reach it.

My first attempt to connect to the lab network did not work. When I tested the earlier target address, I received `Destination Host Unreachable`. I downloaded the **US Machines 5 TLS** profile and started OpenVPN with that configuration:

```bash
sudo openvpn ~/Desktop/machines_us-5.ovpn
```

- `sudo` runs OpenVPN with the privileges required to create the VPN network interface and configure routes.
- `openvpn` starts the VPN client.
- `~/Desktop/machines_us-5.ovpn` is the connection profile downloaded from Hack The Box.

After connecting, I checked whether the active target address was reachable:

```bash
ping -c4 <TARGET_IP>
```

The `-c4` option sends four ICMP echo requests and then stops. I received four replies with no packet loss. I used this test to check basic network reachability before spending time scanning the target. A successful ping does not identify which services are running; it only confirms that the target responded to these ICMP requests.

![OpenVPN client connection](images/01-vpn-client-connection.png)

*Figure 1 – Starting the OpenVPN client with the US Machines 5 profile.*

### 3.2 Enumerating Open Ports and Services

Once the VPN connection was working, I used RustScan to identify open ports. I needed this information to decide which services to inspect and which client tools to use next:

```bash
rustscan -a <TARGET_IP> -- -sV
```

The options in this command are:

- `-a <TARGET_IP>` tells RustScan which host to scan.
- `--` separates RustScan options from the arguments that should be passed to Nmap.
- `-sV` asks Nmap to identify the services and their reported versions on the discovered ports.

The scan identified three open TCP ports:

| Port | Service | Detected version / software |
|---|---|---|
| `21/tcp` | FTP | vsftpd 3.0.3 |
| `22/tcp` | SSH | OpenSSH 8.2p1 Ubuntu 4ubuntu0.2 |
| `80/tcp` | HTTP | Gunicorn |

I used these results to choose the next steps. A port is a numbered entry point that a network service uses to receive connections. FTP transfers files, SSH provides an encrypted remote terminal, and HTTP delivers web pages to a browser. Port `21` is used by FTP for its control connection, port `22` provides SSH access, and port `80` serves HTTP content. I started with the web application because its dashboard provided information about the machine and a downloadable packet capture.

![RustScan enumeration](images/02-rustscan-enumeration.png)

*Figure 2 – Running RustScan against the active target address.*

![Service and version results](images/03-service-version-results.png)

*Figure 3 – Nmap service detection identifying FTP, SSH, and HTTP.*

### 3.3 Inspecting the Web Dashboard

I opened the target in Firefox to check what was available on the HTTP service:

```text
http://<TARGET_IP>/
```

The web application displayed a security dashboard. I reviewed its pages because they provided information about the target's network configuration, current connections, and captured network traffic.

#### IP configuration

I opened the **IP Config** page to check the network interfaces configured on the target:

```text
http://<TARGET_IP>/ip
```

This page displayed the target's network interface information. The `eth0` interface represented the machine's network connection, while `lo` represented its local loopback interface. The page also displayed the interface address, network mask, broadcast address, and packet counters.

I checked this page to identify the interface used for network communication and to understand the difference between the machine's network interface and its local loopback interface.

![Network interface details](images/04-network-interface-details.png)

*Figure 4 – Network interface information displayed by the Cap dashboard.*

#### Active network connections

I opened the **Network Status** page to inspect the sockets and connections active at that time:

```text
http://<TARGET_IP>/netstat
```

The page displayed the target's network sockets and connection states. I could see entries marked `LISTEN`, `ESTABLISHED`, and `TIME_WAIT`.

These states describe different connection conditions. `LISTEN` indicates a service waiting for connections, `ESTABLISHED` indicates an active connection, and `TIME_WAIT` is a state used while a TCP connection is being closed. I checked this page to see which services were waiting for connections and which TCP connections were active or closing.

![Active network connections](images/05-active-network-connections.png)

*Figure 5 – Network socket information displayed by the dashboard.*

### 3.4 Downloading and Inspecting the Security Snapshot

The dashboard also contained a **Security Snapshot (5 Second PCAP + Analysis)** option. A PCAP file stores network packets captured during a period of time. I wanted to inspect this traffic because it could contain details about services communicating with the target.

I opened the snapshot page and reviewed its packet summary. The page reported 138 packets in the capture, all of them TCP packets, with no UDP packets listed. I used the Download button to save the capture for offline analysis.

I moved to the Downloads directory and checked the downloaded files:

```bash
cd ~/Downloads
ls
```

The directory contained `0.pcap` along with other downloaded files. I first tried to read the capture in the terminal:

```bash
cat 0.pcap
```

The terminal displayed binary packet data mixed with fragments of protocol text. A PCAP file is not a normal text file, so `cat` did not present the traffic in a useful format. I opened the capture in Wireshark, which decodes the packets and displays the communication in a readable list.

![Security snapshot summary](images/06-security-snapshot-summary.png)

*Figure 6 – The dashboard's five-second packet capture summary and download option.*

### 3.5 Finding FTP Authentication Traffic in Wireshark

I opened the downloaded captures in Wireshark and applied this display filter to show FTP traffic:

```text
ftp
```

The `ftp` filter narrowed the packet list to traffic Wireshark identified as FTP. The first capture I checked did not contain matching FTP packets. I then opened `0.pcap`, applied the same filter, and found the FTP exchange.

I located these requests and responses in the packet list:

```text
Request: USER nathan
Request: PASS [REDACTED]
Response: 230 Login successful.
```

The `USER` request identified the account as `nathan`. The `PASS` request carried the password, and the server returned `230 Login successful.` This response code means the FTP login was accepted.

I could read the authentication exchange directly in the packet capture because the FTP control traffic was not encrypted. This exposed the username and password to anyone who could capture and inspect that traffic.

![FTP packet analysis](images/07-ftp-packet-analysis.png)

*Figure 7 – FTP requests identified in Wireshark, with the password value concealed.*

### 3.6 Obtaining SSH Access

After the packet analysis, I moved to the SSH service identified during enumeration. SSH provides an encrypted remote terminal session, so I used it to access the Linux machine from Kali. The target address had changed after I restarted the machine, so I used the current address displayed by Hack The Box.

I connected as `nathan`:

```bash
ssh nathan@<TARGET_IP>
```

On the first connection, SSH asked me to confirm the server's host key. I entered `yes`, and the host key was added to the local `known_hosts` file. The SSH session then opened under the `nathan` account.

![SSH session as nathan](images/08-ssh-session-as-nathan.png)

*Figure 8 – An active shell session under the `nathan` account.*

### 3.7 Retrieving the User Flag

After logging in, I listed the files in the home directory to find the user-level flag file:

```bash
ls
```

The listing contained `user.txt`. I read the file with:

```bash
cat user.txt
```

`ls` helped me identify the available file, while `cat` printed its contents in the terminal. The command returned the user flag.

![User flag retrieval](images/09-user-flag-retrieval.png)

*Figure 9 – Reading `user.txt` from the `nathan` account.*

## 4. Privilege Escalation

After obtaining user-level access, I checked the home directory and then searched for Linux file capabilities. I wanted to find whether any executable had a special permission that could allow a process to perform an action normally restricted to root.

### 4.1 Reviewing the Home Directory

I ran:

```bash
ls -la
```

- `-l` displays a detailed listing, including ownership, permissions, file size, and modification time.
- `-a` includes hidden files and directories whose names begin with a dot.

This showed the home directory contents, including `user.txt`, shell configuration files, and hidden entries such as `.cache`.

![Home directory review](images/10-home-directory-review.png)

*Figure 10 – Detailed listing of the `nathan` home directory.*

### 4.2 Checking Linux File Capabilities

I used `getcap` to search for files with Linux capabilities:

```bash
getcap -r / 2>/dev/null
```

The command options and redirection work as follows:

- `getcap` displays capabilities assigned to executable files.
- `-r /` searches recursively from the filesystem root directory.
- `2>/dev/null` redirects standard error to `/dev/null`, hiding error messages such as permission-denied responses while the search runs.

The search returned several files with assigned capabilities. Most of the listed capabilities were related to network operations. The entry that mattered for privilege escalation was:

```text
/usr/bin/python3.8 = cap_setuid,cap_net_bind_service+eip
```

The other results included network-related capabilities on `ping`, `traceroute6.iputils`, `mtr-packet`, and `gst-ptp-helper`.

Linux capabilities give a program specific privileges without making the whole program run as root. In this case, `cap_setuid` allowed Python to change the user ID of its process. The second capability, `cap_net_bind_service`, allows a program to bind to network ports below `1024`; I did not need that permission for this step.

The `+eip` suffix describes three capability sets: `e` means effective, `i` means inheritable, and `p` means permitted. The capability I needed was `cap_setuid`. Linux uses user ID `0` for the root account, so a process allowed to change its user ID could attempt to switch to root.

![Python file capabilities](images/11-python-file-capabilities.png)

*Figure 11 – `getcap` identifying the capabilities assigned to Python 3.8.*

### 4.3 Obtaining a Root Shell

Because Python 3.8 had the `cap_setuid` capability, I used that permission to change the Python process user ID to `0`. I then started a Bash shell from the same process:

```bash
python3.8 -c 'import os; os.setuid(0); os.system("/bin/bash")'
```

The command contains three parts:

1. `import os` loads Python's operating-system functions.
2. `os.setuid(0)` changes the process user ID to `0`, which is the root user ID.
3. `os.system("/bin/bash")` starts a Bash shell from that process.

The shell prompt changed to `root@cap`. I checked the current account with:

```bash
whoami
```

`whoami` prints the name of the account running the current shell. It returned:

```text
root
```

This confirmed that I had obtained a root shell on the Cap machine.

![Root shell confirmation](images/12-root-shell-confirmation.png)

*Figure 12 – Using Python's `cap_setuid` capability to obtain and confirm a root shell.*

### 4.4 Retrieving the Root Flag

After confirming that the shell was running as root, I read the root flag from the root user's home directory:

```bash
cat /root/root.txt
```

The command returned the root flag stored in `/root/root.txt`.

## 5. Results

I completed the following steps on the Cap machine:

- Connected to the Hack The Box lab through the US Machines 5 TLS VPN profile.
- Identified FTP, SSH, and HTTP as open services.
- Inspected the web dashboard, network interface information, and active connections.
- Downloaded and analyzed a PCAP file and located FTP authentication traffic.
- Established an SSH session as `nathan` and retrieved `user.txt`.
- Found the `cap_setuid` capability assigned to Python 3.8.
- Used that capability to obtain a root shell and retrieve `/root/root.txt`.

Two security weaknesses stood out during this exercise. First, FTP transmitted authentication details in readable form, allowing them to be recovered from a packet capture. Second, `/usr/bin/python3.8` had the `cap_setuid` capability, which allowed the `nathan` user to change the process UID to `0` and obtain root access.

---

All testing was performed against the authorized Hack The Box Cap lab machine.
