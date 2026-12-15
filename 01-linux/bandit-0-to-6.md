# Day 1 Notes: Linux CLI, Bandit (Levels 0–6) & WannaCry Case Study

## 1. OverTheWire Bandit (Levels 0 → 6)

| Level | Core Concept | Command(s) Used | Security & CLI Takeaway |
| :--- | :--- | :--- | :--- |
| **0 → 1** | Remote SSH & File Reading | `ssh bandit0@bandit.labs.overthewire.org -p 2220`<br>`ls`, `cat readme` | Connecting over non-standard SSH ports (`-p 2220`) and verifying server host key fingerprints (`known_hosts` / Trust On First Use) to prevent MITM attacks. |
| **1 → 2** | Dashed Filenames (`-`) | `cat ./-` (or `cat -- -`) | A standalone `-` is interpreted as standard input (`stdin`) or a flag. Prefixing `./` forces the shell to treat it as a literal path. |
| **2 → 3** | Spaces & Leading `--` | `cat ./"--spaces in this filename--"` | Spaces split arguments into separate words, while leading `--` triggers option parsing. Combining `./` with quotes handles both safely. |
| **3 → 4** | Hidden Dotfiles | `cd inhere && ls -la` | Files/folders starting with `.` are hidden from standard `ls`. Always enumerate with `ls -la` so hidden configs or keys are not missed. |
| **4 → 5** | File Identification | `file ./*` | Linux does not trust file extensions. `file` reads magic bytes (file headers) to distinguish `ASCII text` from raw binary `data`. |
| **5 → 6** | Recursive Property Search | `find . -type f -size 1033c ! -executable` | Hunting across nested directories using metadata filters: regular files (`-type f`), exact byte size (`1033c`), and negation (`! -executable`). |

---

## 2. Case Study: WannaCry Ransomware Attack (Module 2)

* **Attack Vector & Exploit:** WannaCry (May 2017) was a self-propagating crypto-worm that exploited **EternalBlue (MS17-010)**, a critical remote code execution vulnerability in Microsoft's legacy **SMBv1** protocol (TCP port 445), alongside the **DoublePulsar** backdoor implant.
* **Encryption & Impact:** Infected systems had user files encrypted using **AES-128** (with keys wrapped via **RSA-2048**), appending `.WNCRY` extensions and demanding $300–$600 in Bitcoin. It hit ~230,000+ systems across 150+ countries, severely disrupting organizations like the UK's NHS.
* **The Kill Switch:** Before encrypting files, the malware queried a hardcoded, unregistered domain name. Security researcher Marcus Hutchins registered that domain; once the URL resolved, the worm shut itself down, halting global propagation.
* **Key Defensive Lessons:** Timely patch management (Microsoft had released patch MS17-010 two months before the outbreak), disabling outdated protocols like SMBv1, network segmentation, and maintaining offline backups.

---

## 3. Linux Commands, Processes & Bash Scripting (Module 3)

### Core File & Process Operations
* **File & Directory Management:** `pwd`, `ls -la`, `cd`, `mkdir -p`, `touch`, `cp -r`, `mv`, `rm -rf`, `cat`, `head`, `tail`, `less`.
* **Permissions & Ownership:** `chmod` (octal modes like `755`, `644`, `400` and symbolic modes like `+x`), `chown`, `chgrp`.
* **Process & System Monitoring:** `ps aux` (list running processes), `top` / `htop` (live resource usage), `kill -9 <PID>` (terminate processes), `df -h` (disk space), `free -h` (memory usage).

### Bash Scripting Fundamentals
* **Shebang & Execution:** Start scripts with `#!/bin/bash`, grant execute permission (`chmod +x script.sh`), and run with `./script.sh`.
* **Variables & User Input:**
  ```bash
  target="127.0.0.1"      # No spaces around '='
  echo "Scanning $target"
  read -p "Enter port: " port

  if [ "$port" -eq 22 ]; then
    echo "SSH port selected"
elif [ "$port" -eq 80 ]; then
    echo "HTTP port selected"
else
    echo "Other port: $port"
fi

tools=("nmap" "wireshark" "burpsuite" "gobuster")
echo "${tools[0]}"       # Access first element (nmap)
echo "${tools[@]}"       # Print all elements
echo "${#tools[@]}"      # Array length
unset 'tools[1]'         # Remove element at index 1 (wireshark)


