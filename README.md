# OSS Capstone Project: The Open Source Audit

**Name:** Dipanshu Joshi
**Reg No:** 24BAI10707
**Slot:** A24
**Course:** Open Source Software
**College:** VIT Bhopal University

---

## Software Chosen

**Git**

* Category: Version Control System
* License: GPL v2
* Created by Linus Torvalds (2005)

I chose Git because I already use it in my daily workflow. Through this project, I wanted to understand not just how to use Git commands, but how it works internally, its philosophy, and its role in the open-source ecosystem.

---

## Repository Contents

| File                      | Description                                                                         |
| ------------------------- | ----------------------------------------------------------------------------------- |
| `SystemIdentityReport.sh` | Displays system information such as kernel version, user, uptime, and OS details    |
| `FOSSPackageInspector.sh` | Checks if a package is installed, shows its version, and prints a short description |
| `PermissionAuditor.sh`    | Analyzes key directories and displays their size, owner, and permissions            |
| `LogFile.sh`              | Reads a log file and counts occurrences of a keyword                                |
| `Manifesto.sh`            | Generates a personalized open-source manifesto based on user input                  |

---

## How to Run the Scripts

### Step 1: Make scripts executable

```bash
chmod +x *.sh
```

### Step 2: Run scripts

**Script 1 — System Identity Report**

```bash
./SystemIdentityReport.sh
```

**Script 2 — FOSS Package Inspector**

```bash
./FOSSPackageInspector.sh [package_name]
```

* If no package is provided, it defaults to `git`

**Script 3 — Disk and Permission Auditor**

```bash
./PermissionAuditor.sh
```

**Script 4 — Log File Analyzer**

```bash
./LogFile.sh <logfile> [keyword]
```

Example:

```bash
./LogFile.sh /var/log/syslog error
```

**Script 5 — Manifest Generator**

```bash
./Manifesto.sh
```

---

## Requirements

* Linux system or macOS terminal
* Bash shell (pre-installed)
* Git installed

  * On Ubuntu: `sudo apt install git`
  * On macOS: `brew install git`

---

## Notes

* All scripts were tested on a Linux environment.
* Each script includes comments explaining its functionality.
* Screenshots of execution are included in the project report.

---

## References

* https://gnu.org/philosophy/free-sw.html
* https://git-scm.com/book
* https://opensource.org/osd
* https://catb.org/~esr/writings/cathedral-bazaar
* https://survey.stackoverflow.co/2023
* https://spdx.org/licenses/GPL-2.0-only.html
* https://github.com/git/git
