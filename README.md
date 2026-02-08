# Digital Forensics & Incident Response (DFIR) Toolkit

## Overview
This project is a Python-based Digital Forensics and Incident Response (DFIR) toolkit designed to assist in post-incident investigation on a host system.

It focuses on collecting forensic artifacts, preserving evidence integrity, and reconstructing activity timelines using only the Python standard library.

---

## Key Capabilities
- File metadata collection (created, modified, accessed times)
- Cryptographic hash generation for evidence integrity
- Forensic timeline reconstruction
- Structured JSON report generation
- Modular and extensible architecture

---

## Project Structure
dfir_toolkit/
├── collector/
│ ├── init.py
│ ├── file_metadata.py
│ ├── hash_collector.py
│ └── timeline_builder.py
├── data/
│ └── evidence.json
├── reports/
│ └── forensic_report.json
├── main.py
└── README.md

---

## How It Works

### Evidence Collection
The toolkit scans a target directory and collects file metadata including:
- Creation time
- Last modification time
- Last access time

### Evidence Integrity
Each file is hashed using the SHA256 algorithm to ensure integrity and detect potential tampering during investigation.

### Timeline Reconstruction
Collected events are ordered chronologically to reconstruct a sequence of file activity that may indicate malicious behavior.

---

## Technologies Used
- Python
- os
- hashlib
- json
- datetime

All components rely exclusively on the Python standard library.

---

## How to Run

From the project root directory:

```bash
python main.py
