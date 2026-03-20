# 🛠️ FsocietyTool

A multi-purpose command-line tool for basic reconnaissance, OSINT, and networking tasks.  
Inspired by hacker-style interfaces, **FsocietyTool** provides several utilities in one place with a simple interactive menu.

---

## ⚠️ Disclaimer

This tool is intended **for educational and ethical use only**.  
Do **NOT** use it against systems, networks, or individuals without proper authorization.

The developer is **not responsible** for any misuse or damage caused by this tool.

---

## 🚀 Features

- 🌐 **IP Lookup**  
  Retrieve information about an IP address (location, ISP, etc.)

- 🔎 **Port Scanner**  
  Scan open ports on a target using `nmap`

- 💥 **DoS Attacker**  
  Sends UDP packets to a target (for testing/stress purposes only)

- 📧 **GitHub Email Finder**  
  Extract emails from public GitHub events

- 📱 **Phone Lookup**  
  Get carrier, location, timezone, and number type

- 🌍 **Find Website IP**  
  Resolve a domain name to its IP address

- 📸 **Instagram Info Lookup**  
  Retrieve public profile information

- 💾 **Save Results**  
  Option to save outputs into a file

---

## 🖥️ Requirements

- Python **3.8+**
- Internet connection

---

## 📦 Installation

### 1. Clone the repository

```
git clone [https://github.com/github.com/SkyzzTech/Multi-Tool.git](https://github.com/SkyzzTech/Multi-Tool.git)
```

### 2. Go to the repertory
```
cd fsocietytool
```
### 3. Install dependencies
```
pip install requests phonenumbers pystyle instaloader
```
### 4. Download Nmap
For linux:
```
sudo apt install nmap
```
For Termux:
```
pkg install nmap
```
### 5. Run
```
python main.py
```

