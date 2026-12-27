<div align="center">

# 🐧 Linux Practical Mastery Report

**Basic Commands • System Administration • Process Monitoring • Network Security**

![Kali Linux](https://img.shields.io/badge/Kali_Linux-VirtualBox-268BEE?style=for-the-badge&logo=kalilinux&logoColor=white)
![Tasks](https://img.shields.io/badge/Tasks-52%2F52-16C784?style=for-the-badge)
![Accuracy](https://img.shields.io/badge/Accuracy-100%25-16C784?style=for-the-badge)
![Grade](https://img.shields.io/badge/Grade-A%2B-1DA1F2?style=for-the-badge)

**Ubaid Ur Raza** · September 14–15, 2026 · Practical, zero-hint assessment

### [📄 Read the full report (PDF)](Ubaid_Raza_Linux_Master_Performance_Report.pdf)

</div>

---

## About

This repository documents my hands-on Linux command-line practice on **Kali Linux (VirtualBox)**. Every task was performed live in the terminal without hints, covering file management, text inspection, system diagnostics, user and group administration, service and process monitoring, networking, and firewall management.

## Results at a glance

| Assessment | Date | Score | Grade |
|---|---|:---:|:---:|
| Kali Linux Practical Examination (core terminal) | Sep 14, 2026 | **37 / 37** | A+ |
| Kali Linux Administration Practical (users & groups) | Sep 15, 2026 | **9 / 9** | A+ |
| Latest practical test (services, processes, firewall) | Sep 2026 | **6 / 6** | Cleared |
| **Combined portfolio** | | **52 / 52** | **A+** |

## Competency matrix

| Domain | Verified commands / skills | Tasks | Status |
|---|---|:---:|:---:|
| File & Directory Navigation | `ls` `ls -a` `cd` `pwd` `tree` `mkdir` `rmdir` `rm` `rm -r` | 12 | ✅ Mastered |
| Text Processing & Inspection | `grep` `head` `tail` `wc` `tac` `sort` `file` `less` `cat` `echo` `nano` `touch` | 14 | ✅ Mastered |
| System & Hardware Diagnostics | `id` `lsblk` `lspci` `uname` `whoami` `hostname` `env` `ps` `free` `df` `uptime` | 7 | ✅ Mastered |
| Networking & Connectivity | `ifconfig` `ip a` `arp` `ping` `netstat` `nslookup` | 4 | ✅ Mastered |
| User & Group Administration | `useradd` `userdel` `usermod` `groupadd` `groupdel` `chage` · account expiry | 9 | ✅ Mastered |
| Services & Process Management | `systemctl` `service` `top` `htop` | 4 | ✅ Mastered |
| User / Session Enumeration | `finger` | 1 | ✅ Mastered |
| Firewall / Host Security | `ufw` | 1 | ✅ Mastered |

## Highlights

- **Typo recovery:** mistyped `lsbik`, read the shell's feedback, and corrected it to `lsblk` straight away.
- **Wildcards vs. literal strings:** explained why `ls "*.txt"` fails (the quotes stop expansion) while `ls *.txt` lets the shell expand the glob.
- **User lifecycle end to end:** created, renamed, regrouped and deleted accounts, set a custom UID/GID, and applied password aging and account expiry with `chage` and `usermod -e`.

## Administration tasks (Sep 15, 2026)

| # | Task | Command |
|:---:|---|---|
| 01 | Delete the `student` user | `sudo userdel student` |
| 02 | Create the `developer` user | `sudo useradd developer` |
| 03 | Create user `tester` with UID 1050 | `sudo useradd -u 1050 tester` |
| 04 | Rename `tester` to `qa_engineer` | `sudo usermod -l qa_engineer tester` |
| 05 | Create `testgroup` with GID 2000 | `sudo groupadd -g 2000 testgroup` |
| 06 | Rename `cyber` to `supercyber` | `sudo usermod -l supercyber cyber` |
| 07 | Delete `testgroup` | `sudo groupdel testgroup` |
| 08 | Inspect password aging for `developer` | `sudo chage -l developer` |
| 09 | Set account expiry to Dec 31, 2026 | `sudo usermod -e 2026-12-31 developer` |

## Command reference

<details>
<summary><b>File & directory navigation</b></summary>

```bash
pwd                  # show the current directory
ls                   # list files
ls -a                # include hidden files
cd /etc              # change directory
tree                 # show the directory tree
mkdir lab            # create a directory
rmdir lab            # remove an empty directory
rm notes.txt         # remove a file
rm -r lab            # remove a directory and its contents
```
</details>

<details>
<summary><b>Text processing & inspection</b></summary>

```bash
cat notes.txt        # print a file
tac notes.txt        # print a file with lines reversed
head -n 5 notes.txt  # first 5 lines
tail -n 5 notes.txt  # last 5 lines
wc -l notes.txt      # count lines
sort names.txt       # sort lines alphabetically
grep root /etc/passwd  # search for a pattern
file /bin/ls         # identify the file type
less /etc/passwd     # page through a file
echo "hello" > notes.txt  # write text to a file
touch new.txt        # create an empty file
nano notes.txt       # edit in the terminal
```
</details>

<details>
<summary><b>System & hardware diagnostics</b></summary>

```bash
whoami               # current user
id                   # UID, GID and groups
hostname             # machine name
uname -a             # kernel and system info
lsblk                # block devices and partitions
lspci                # PCI hardware
env                  # environment variables
ps aux               # running processes
free -h              # memory usage
df -h                # disk usage
uptime               # uptime and load average
```
</details>

<details>
<summary><b>Networking & connectivity</b></summary>

```bash
ifconfig             # interfaces (legacy net-tools)
ip a                 # interfaces and addresses
arp -a               # ARP table
ping -c 4 8.8.8.8    # test connectivity
netstat -tuln        # listening TCP/UDP ports
nslookup example.com # DNS lookup
```
</details>

<details>
<summary><b>Services, processes & sessions</b></summary>

```bash
sudo systemctl status ssh   # service status (systemd)
sudo systemctl start ssh    # start a service
sudo systemctl enable ssh   # start at boot
sudo service ssh status     # legacy service interface
top                         # live process and load monitor
htop                        # interactive process viewer
finger                      # logged-in users and session info
```
</details>

<details>
<summary><b>Firewall (ufw)</b></summary>

```bash
sudo ufw status verbose     # current rules
sudo ufw enable             # turn the firewall on
sudo ufw allow 22/tcp       # allow SSH
sudo ufw deny 23            # block Telnet
```
</details>

## Evidence

Original scorecards from the two practical sessions:

<p align="center">
  <img src="scorecard-core-terminal.jpg" alt="Kali Linux Practical Examination Scorecard, 37/37" width="49%">
  <img src="scorecard-administration.jpg" alt="Kali Linux Administration Practical Scorecard, 9/9" width="49%">
</p>

## Report preview

<p align="center">
  <a href="Ubaid_Raza_Linux_Master_Performance_Report.pdf">
    <img src="report-preview.png" alt="Page 1 of the Linux Practical Mastery Report" width="70%">
  </a>
</p>

> **Note:** The two scorecards above are the visual evidence for the 37/37 and 9/9 results. The six commands from the latest test (`systemctl`, `service`, `finger`, `top`, `htop`, `ufw`) are recorded from my own report of that session.

## Repository structure

```
.
├── README.md
├── Ubaid_Raza_Linux_Master_Performance_Report.pdf
├── report-preview.png
├── scorecard-core-terminal.jpg
└── scorecard-administration.jpg
```

---

<div align="center">
<sub>Practised on Kali Linux · Learning in public on the road to cybersecurity</sub>
</div>
