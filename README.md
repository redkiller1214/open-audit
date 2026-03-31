# 🔍 Open Audit – FOSS System Auditing Toolkit

## 📌 Description

**Open Audit** is a collection of Bash scripts designed to perform system auditing tasks in a Linux environment.
The project demonstrates practical usage of **Free and Open Source Software (FOSS)** tools to inspect system identity, packages, disk usage, logs, and user philosophy.

This project was developed as part of an **Open Source Software course** to showcase scripting, automation, and system-level auditing.

---

## 🚀 Features

* 🖥️ System identity and environment reporting
* 📦 Package inspection and metadata extraction
* 💾 Disk usage and permission auditing
* 📜 Log file analysis with keyword detection
* ✍️ Interactive manifesto generation

---

## 🛠 Tech Stack

* **Language:** Bash (Shell Scripting)
* **Platform:** Linux (Ubuntu/Kali)

---

## 📂 Project Structure

```bash
open-audit/
│── script1.sh   # System Identity Report
│── script2.sh   # FOSS Package Inspector
│── script3.sh   # Disk & Permission Auditor
│── script4.sh   # Log File Analyzer
│── script5.sh   # Open Source Manifesto Generator
│── README.md
```

---

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/redkiller1214/open-audit.git

# Navigate into the project directory
cd open-audit

# Give execution permissions
chmod +x *.sh
```

---

## ▶️ Usage

### 1️⃣ System Identity Report

```bash
./script1.sh
```

Displays:

* OS details
* Kernel version
* Python version
* System uptime

---

### 2️⃣ FOSS Package Inspector

```bash
./script2.sh
```

* Checks if a package is installed
* Displays version, status, and description
* Prints a philosophy note about the software

---

### 3️⃣ Disk & Permission Auditor

```bash
./script3.sh
```

* Audits key directories:

  * `/etc`, `/var/log`, `/home`, `/usr/bin`, `/tmp`
* Displays:

  * Permissions
  * Owner & group
  * Disk usage

---

### 4️⃣ Log File Analyzer

```bash
sudo ./script4.sh /var/log/syslog error
```

* Counts occurrences of a keyword
* Handles invalid/empty input
* Displays last 5 matching log entries

---

### 5️⃣ Open Source Manifesto Generator

```bash
./script5.sh
```

* Interactive script
* Generates a personalized manifesto
* Saves output as:

```
manifesto_<username>.txt
```

---


## 💡 Key Concepts Demonstrated

* Shell scripting fundamentals
* Loops and conditionals
* File handling and text processing
* System-level commands
* User interaction in CLI
* Open-source philosophy

---


## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Submit a Pull Request

---

## 🛡️ License

This project uses open-source principles.
Python-related references follow the **Python Software Foundation License**.

---

## 👨‍💻 Author

**Keshav Pandey**
Registration No: 24MIM10211

---
