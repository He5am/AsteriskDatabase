# 📘 Asterisk Database Exploration

## 🧠 System Information

| Component | Version |
|------------|----------|
| **Asterisk** | 16.30.0 |
| **Database Server** | 5.5.65-MariaDB |
| **FreePBX** | 15.0.23.25 |

---

This repository documents my **journey of analyzing how Asterisk logs call data** inside its database — especially the `cdr` (Call Detail Records) table.

Through a series of **controlled call tests**, I study how different call scenarios (answered, missed, busy, rejected, IVR-routed, etc.) are stored and interpreted by Asterisk.

Each section includes:
- Real call test cases and raw `cdr` outputs  
- Field-by-field explanations (`lastapp`, `disposition`, `dcontext`, `billsec`, etc.)  
- Behavioral insights about Asterisk’s internal logic  
- Practical notes for developers and VoIP engineers

The goal of this documentation is to **build a precise, technical understanding** of how Asterisk records every possible call state — forming a reliable reference for debugging, reporting, and system design.

---

**Author:** Hesam  
**Topic:** Asterisk CDR Behavior Analysis  
**Repo Purpose:** Research & Documentation  
