# Day 3 — Complete Cybersecurity Sprint Notes

**Date:** December 16, 2026  
**Tracks Covered:**
1. OverTheWire Bandit (Levels 12 → 18)
2. TuteDude Cybersecurity — Module 5 (Application Security & Penetration Testing)
3. Kali Linux — Permissions & Ownership Lab

---

## Part 1: OverTheWire Bandit (Levels 12 → 18)

**Focus:** Hex reversal, multi-layer archive peeling, SSH key authentication, Windows ACL permissions (`icacls`), raw TCP vs. SSL/TLS services, port scanning (`nmap`), and file comparison (`diff`).

### Summary of Concepts & Commands

| Level | Core Concept | Key Commands / Flags |
| :--- | :--- | :--- |
| **12 → 13** | Hex dump reversal & nested compression peeling (`gzip`, `bzip2`, `tar`) | `mktemp -d`, `xxd -r`, `file`, `gunzip`, `bunzip2`, `tar -xvf` |
| **13 → 14** | SSH private key authentication & Windows file permissions | `scp -P 2220`, `icacls /inheritance:r /grant:r`, `ssh -i` |
| **14 → 15** | Submitting data over raw plaintext TCP sockets | `nc localhost 30000` |
| **15 → 16** | Submitting data over encrypted SSL/TLS sockets | `openssl s_client -connect localhost:30001 -ign_eof -quiet` |
| **16 → 17** | Port scanning, SSL service detection, & SSH stream redirection | `nmap -sV -p 31000-32000 localhost`, `openssl s_client` |
| **17 → 18** | Line-by-line file comparison | `diff passwords.old passwords.new` |

---

### Step-by-Step Walkthrough

#### Level 12 → Level 13: Hex Dump & Multi-Layer Compression
* **Goal:** Convert `data.txt` from an ASCII hex dump back to binary and unpack repeated compression wrappers.
* **Execution:**
  ```bash
  # Create an isolated workspace in /tmp
  mktemp -d
  cp ~/data.txt /tmp/tmp.XXXXXX/
  cd /tmp/tmp.XXXXXX/

  # Reverse hex dump into raw binary
  xxd -r data.txt > data

  # Inspect magic bytes before every decompression step
  file data

  # Peel layers based on `file` output:
  # 1. gzip -> rename with .gz and unpack
  mv data data.gz && gunzip data.gz && file data
  # 2. bzip2 -> rename with .bz2 and unpack
  mv data data.bz2 && bunzip2 data.bz2 && file data
  # 3. tar -> extract archive
  tar -xvf data
  ```
* **Key Takeaway:** Linux decompression tools (`gunzip`, `bunzip2`) rely on file extensions, whereas `file` inspects the actual magic bytes. Never `cat` an unknown binary file before checking `file`.

---

#### Level 13 → Level 14: SSH Private Key Authentication
* **Goal:** Authenticate as `bandit14` using `sshkey.private`.
* **Constraint:** OverTheWire's `gibson-1` backend blocks SSH logins originating from `localhost` (`127.0.0.1`) inside the game server, so the key must be copied to the local Windows machine first.
* **Execution (Windows PowerShell):**
  ```powershell
  # Download the private key via SCP
  scp -P 2220 bandit13@bandit.labs.overthewire.org:/home/bandit13/sshkey.private .

  # Restrict permissions (Windows equivalent of chmod 600)
  icacls sshkey.private /inheritance:r /grant:r "$($env:USERNAME):F"

  # Authenticate with the private key
  ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
  ```
* **Key Takeaway:** OpenSSH rejects private keys that are readable by other local users. On Windows, `icacls` replaces `chmod 600`.

---

#### Level 14 → Level 15: Plaintext TCP Submission
* **Goal:** Submit the `bandit14` password (stored in `/etc/bandit_pass/bandit14`) to `localhost` port `30000`.
* **Execution:**
  ```bash
  cat /etc/bandit_pass/bandit14 | nc localhost 30000
  ```
* **Key Takeaway:** `nc` (Netcat) opens raw, unencrypted TCP connections for reading and writing data across network sockets.

---

#### Level 15 → Level 16: SSL/TLS Encrypted Submission
* **Goal:** Submit the `bandit15` password to `localhost` port `30001` over SSL/TLS.
* **Execution:**
  ```bash
  cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -ign_eof -quiet
  ```
* **Key Takeaway:** `-ign_eof` prevents `openssl s_client` from disconnecting immediately upon reaching EOF from stdin, while `-quiet` suppresses certificate/handshake output and prevents lines starting with `R` or `Q` from triggering TLS control commands.

---

#### Level 16 → Level 17: Port Scanning & SSL Service Enumeration
* **Goal:** Scan ports `31000–32000` on `localhost`, identify the SSL-enabled credential service, and retrieve the `bandit17` RSA private key.
* **Execution:**
  ```bash
  # Discover open ports and probe service versions/SSL wrappers
  nmap -sV -p 31000-32000 localhost
  ```
  * Port `31790/tcp` returned `ssl/unknown` and prompted for the current password.
  * Streamed the returned RSA key directly to a local file from Windows PowerShell:
  ```powershell
  ssh bandit16@bandit.labs.overthewire.org -p 2220 "cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:31790 -ign_eof -quiet" > bandit17.key
  (Get-Content bandit17.key | Select-String -NotMatch "^Correct!") | Set-Content -Encoding Ascii bandit17.key
  icacls bandit17.key /inheritance:r /grant:r "$($env:USERNAME):F"
  ssh -i bandit17.key bandit17@bandit.labs.overthewire.org -p 2220
  ```
* **Key Takeaway:** `nmap -sV` distinguishes plain `echo` listeners from SSL-wrapped services (`ssl/echo` vs. `ssl/unknown`).

---

#### Level 17 → Level 18: File Diffing
* **Goal:** Find the single modified password line between `passwords.old` and `passwords.new`.
* **Execution:**
  ```bash
  diff passwords.old passwords.new
  ```
* **Key Takeaway:** In `diff` output, `<` marks the line removed from the first file (`passwords.old`), and `>` marks the new line added in the second file (`passwords.new`).

---

## Part 2: TuteDude Module 5 — Application Security & Penetration Testing

**Progress:** Completed (5h 36m) — Course progress at **44% (27 / 61 lectures)**  
*Note: Assignment 6 is pending submission.*

### Topics Covered
* **How Websites Work** (24m)
* **WebApp Security Concepts** — Cookies, Sessions (23m)
* **Hacking Your First Website** (13m)
* **Ubuntu Setup & Linux File Sharing** (21m)
* **Introduction to Apache: Hosting Your First Server** (16m)
* **Website Defacement Practical** (48m)
* **Setting Up Burp Suite** (13m)
* **OWASP Top 10 (2025 Edition) — Part 1 & Part 2** (57m + 17m)
* **Bug Bounty Workflow — Part 1 (Reconnaissance)** (59m)
* **Bug Bounty Workflow — Part 2 (CSRF & RCE)** (46m)

---

## Part 3: Kali Linux — Permissions & Ownership Lab

**Focus:** Mastering `chmod` (symbolic & octal), `chown`, and `chgrp` as preparation for SUID privilege escalation (Bandit Levels 19–20).

### Permission Bits Reference
* `r` (read) = `4` | `w` (write) = `2` | `x` (execute) = `1`
* Grouped in threes: **Owner** | **Group** | **Others**

### Commands Executed & Verified
```bash
# 1. Setup workspace & test files (default umask produces rw-rw-r-- / 664)
mkdir -p ~/perms_lab && cd ~/perms_lab
echo "echo 'Script executed successfully!'" > test.sh
echo "secret data" > secret.txt
ls -la

# 2. Symbolic & octal permission changes with chmod
chmod +x test.sh          # Adds execute permission
./test.sh                 # Output: Script executed successfully!

chmod 600 secret.txt      # -rw------- (owner read/write only)
chmod 755 test.sh         # -rwxr-xr-x (owner full; group/others read & execute)

# 3. Ownership changes with chown & chgrp
whoami && id -gn
sudo chown root:root secret.txt
cat secret.txt            # Output: Permission denied (owned by root, mode 600)

sudo chgrp $(id -gn) secret.txt              # Restore group only
sudo chown $(whoami):$(id -gn) secret.txt    # Restore full user ownership
cat secret.txt                               # Output: secret data
```

---

## Git Push Command
```powershell
git add .
git commit -m "Day 3 Complete: Bandit 12-18, TuteDude Module 5, Kali Permissions Lab"
git push
```