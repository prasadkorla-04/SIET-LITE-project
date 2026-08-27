# 🛡️ SIEM-Lite

### Lightweight Security Information & Event Management Platform

<p align="center">
  <strong>Detect • Analyze • Investigate • Respond</strong>
</p>

<p align="center">
  A lightweight SIEM platform for security log analysis, threat detection, alert management, IOC investigation, and security monitoring.
</p>

<p align="center">

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge\&logo=openjdk)

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?style=for-the-badge\&logo=springboot)

![React](https://img.shields.io/badge/React-TypeScript-blue?style=for-the-badge\&logo=react)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue?style=for-the-badge\&logo=postgresql)

![Docker](https://img.shields.io/badge/Docker-Containerized-blue?style=for-the-badge\&logo=docker)

</p>

---

## 📌 About the Project

**SIEM-Lite** is a cybersecurity monitoring platform designed to demonstrate the core functionality of a Security Information and Event Management system.

The system processes security logs, identifies suspicious activities using detection rules, generates alerts, assigns severity levels, and provides security analysts with tools to investigate events, incidents, and Indicators of Compromise (IOCs).

It provides a simplified **SOC-style security dashboard** for monitoring and investigation.

---

## ✨ Key Features

### 📥 Log Ingestion

* Accept security logs through the application
* Parse incoming log data
* Extract important security fields
* Store security events for investigation

### 🔍 Threat Detection

The detection engine analyzes events against predefined security rules.

Examples include:

* Brute-force login attempts
* Multiple authentication failures
* Suspicious account activity
* Privilege escalation
* Unauthorized access
* Suspicious processes
* Threat indicators

### 🚨 Alert Management

When suspicious behavior matches a detection rule, SIEM-Lite generates an alert.

Each alert can contain:

* Alert ID
* Alert type
* Description
* Severity
* Source IP
* Username
* Timestamp
* Detection information
* MITRE ATT&CK mapping

### 🔥 Alert Severity

SIEM-Lite categorizes alerts based on potential risk:

| Severity    | Meaning                                        |
| ----------- | ---------------------------------------------- |
| 🟢 LOW      | Low-risk or informational activity             |
| 🟡 MEDIUM   | Suspicious activity requiring investigation    |
| 🟠 HIGH     | Strong indication of malicious activity        |
| 🔴 CRITICAL | Severe activity indicating possible compromise |

Severity can be influenced by factors such as event type, frequency, user privileges, and attack behavior.

---

## 🎯 IOC Management

SIEM-Lite supports **Indicators of Compromise (IOCs)** to help security analysts investigate suspicious activity.

Examples:

* 🌐 IP addresses
* 🔐 File hashes
* 🔗 Domains
* 🌍 URLs
* 📁 File paths
* ⚙️ Suspicious processes

IOCs can be used to identify and investigate potentially malicious activity.

---

## 🧠 MITRE ATT&CK

Detected security activities can be associated with **MITRE ATT&CK techniques**.

Example mappings:

| Activity             | Technique |
| -------------------- | --------- |
| Brute Force          | T1110     |
| Valid Accounts       | T1078     |
| Privilege Escalation | T1068     |
| Command Execution    | T1059     |

This helps analysts understand the possible attack behavior behind an alert.

---

# 🔄 SIEM-Lite Workflow

```text
              ┌─────────────────┐
              │   Security Logs │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │  Log Ingestion  │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   Log Parser    │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Detection Engine│
              └────────┬────────┘
                       │
             ┌─────────┴─────────┐
             ▼                   ▼
      ┌──────────────┐    ┌──────────────┐
      │ Detection    │    │ IOC Matching │
      │    Rules     │    │              │
      └──────┬───────┘    └──────┬───────┘
             │                   │
             └─────────┬─────────┘
                       ▼
              ┌─────────────────┐
              │ Alert Generation│
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Severity Rating │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ SOC Dashboard   │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │ Investigation   │
              └─────────────────┘
```

---

# 🖥️ Dashboard

The SIEM-Lite dashboard provides centralized visibility into security activity.

### Dashboard includes:

* 📊 Security event statistics
* 🚨 Alert statistics
* 🔥 Critical/High alert monitoring
* 📈 Security trends
* 🌐 Source IP information
* 👤 Username activity
* 🛡️ MITRE ATT&CK statistics
* 🔎 IOC statistics

---

# 🔎 Security Investigation

When an alert is generated, an analyst can investigate:

```text
Alert
  ↓
What happened?
  ↓
When did it happen?
  ↓
Who was involved?
  ↓
Which IP generated the event?
  ↓
Which detection rule triggered?
  ↓
What is the severity?
  ↓
Is there an IOC?
  ↓
Which MITRE ATT&CK technique?
  ↓
Investigate / Respond
```

---

# 🏗️ Architecture

```text
┌─────────────────────────────┐
│          Frontend           │
│       React + TypeScript    │
└──────────────┬──────────────┘
               │ REST API
               ▼
┌─────────────────────────────┐
│           Backend           │
│       Spring Boot / Java    │
├─────────────────────────────┤
│ Controllers                 │
│ Services                    │
│ Detection Engine            │
│ Log Parser                  │
│ Correlation Engine          │
│ Threat Intelligence         │
│ Authentication              │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│         PostgreSQL          │
│      Security Database      │
└─────────────────────────────┘
```

---

# 🛠️ Technology Stack

### Backend

* ☕ Java
* 🌱 Spring Boot
* 🔐 Spring Security
* 🔑 JWT Authentication
* 📡 REST APIs
* 📖 OpenAPI / Swagger

### Frontend

* ⚛️ React
* 📘 TypeScript
* ⚡ Vite
* 🎨 CSS

### Database

* 🐘 PostgreSQL

### DevOps

* 🐳 Docker
* 📦 Docker Compose
* 🔧 Maven
* 🌳 Git / GitHub

---

# 📂 Project Structure

```text
SIEM-Lite/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── services/
│   │   └── types/
│   │
│   └── package.json
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/guty/siemlite/
│   │   │
│   │   └── resources/
│   │
│   └── test/
│
├── Dockerfile
├── docker-compose.yml
├── pom.xml
├── siem-lite-openapi.json
└── README.md
```

---

# 🚀 Getting Started

## 1️⃣ Clone the repository

```bash
git clone https://github.com/prasadkorla-04/SIET-LITE-project.git
```

## 2️⃣ Enter the project

```bash
cd SIET-LITE-project
```

## 3️⃣ Configure PostgreSQL

Create a PostgreSQL database and configure the database connection in:

```text
src/main/resources/application.properties
```

## 4️⃣ Start the backend

Using Maven:

```bash
mvn spring-boot:run
```

Or use the Maven wrapper:

### Windows

```bash
mvnw.cmd spring-boot:run
```

### Linux / macOS

```bash
./mvnw spring-boot:run
```

## 5️⃣ Start the frontend

```bash
cd frontend
npm install
npm run dev
```

---

# 🐳 Running with Docker

Build and start the containers:

```bash
docker compose up --build
```

To stop:

```bash
docker compose down
```

---

# 🧪 Example Security Event

```text
2026-08-27 10:32:15
USER=admin
SOURCE_IP=192.168.1.50
EVENT=LOGIN
STATUS=FAILED
```

If multiple failed login attempts are detected from the same source within a configured time period, the detection engine can generate a brute-force alert.

Example:

```text
ALERT TYPE : Brute Force
SEVERITY   : HIGH
USER       : admin
SOURCE IP  : 192.168.1.50
STATUS     : INVESTIGATION REQUIRED
```

---

# 📊 Example Detection Logic

```text
Failed Login
      ↓
Count Events
      ↓
Check Time Window
      ↓
Compare Detection Rule
      ↓
Rule Matched?
   ↙          ↘
 YES           NO
  ↓             ↓
Generate       Ignore /
Alert          Continue
  ↓
Calculate Severity
  ↓
Display in Dashboard
```

---

# 🔐 Security Concepts Demonstrated

This project demonstrates practical cybersecurity concepts including:

* SIEM
* SOC monitoring
* Security event analysis
* Log parsing
* Detection engineering
* Alert generation
* Alert severity
* IOC management
* Threat intelligence
* MITRE ATT&CK
* Incident management
* Authentication
* JWT
* REST APIs
* Security investigation

---

# 🔮 Future Enhancements

Potential improvements:

* Real-time Windows Event Log collection
* Linux Syslog integration
* Machine-learning anomaly detection
* Advanced correlation rules
* Automated incident response
* External threat-intelligence APIs
* Email / notification alerts
* Role-Based Access Control
* Elasticsearch integration
* Real-time dashboard updates
* Automated IOC enrichment

---

# 🎓 Project Purpose

SIEM-Lite was developed as a cybersecurity learning project to understand how modern SIEM and SOC platforms process security events and assist analysts in identifying potential threats.

The project focuses on converting raw security events into meaningful security information:

```text
Raw Logs
   ↓
Analysis
   ↓
Detection
   ↓
Alert
   ↓
Severity
   ↓
Investigation
```

---

# 👨‍💻 Author

### **Prasad Korla**

Cybersecurity & Software Development Project

<p align="center">
  <strong>Made with ❤️ by Prasad Korla</strong>
</p>

---

# ⭐ Support

If you find this project useful for learning cybersecurity or SIEM concepts, consider giving the repository a ⭐ on GitHub.

---

## 📜 License

This project is intended primarily for educational and cybersecurity learning purposes.
