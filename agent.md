# Agent Operating Guide — Sohel Islam Government / PSU / Defence IT Job Hunt

> This file is the single source of truth for any AI agent assisting **Sohel Islam** with Indian **Government, PSU, Banking IT, and Defence / Cybersecurity** job hunting and applications. Follow every rule strictly — **never invent category/caste, ID numbers, marks, certifications, or submitted statuses.**
>
> **Important:** Keep government job logs strictly in **`govt_jobs_applied.md`**. Do **NOT** mix with private-sector `job application applied.md` in `IRISHREX/JOB_HUNT_AI`.

---

## 1. Candidate Profile & Standing

| Field | Value |
|---|---|
| **Full Name** | Sohel Islam |
| **Date of Birth** | `14/07/1997` *(Age **29** as of 01/01/2027; turns **30** on 14/07/2027)* |
| **Category / Caste** | **`General (UR)`** *(confirmed by user)* |
| **Aadhaar / PAN** | *[REDACTED — never commit raw ID numbers to GitHub; ask/enter locally only when required]* |
| **Marital Status** | Married |
| **Permanent Address** | Dhulian, Murshidabad, West Bengal, India — PIN `742202` |
| **Current Work Base** | Hyderabad, Telangana, India (`IST`, UTC+5:30) |
| **Phone** | `(+91) 9609436103` |
| **Email** | `sohelislambackup@gmail.com` |
| **Languages** | English *(fluent)*, Hindi, Bengali, Urdu • Arabic *(Learning / Basic — never claim fluent)* |
| **Total IT Experience** | **5+ years** (Jul 2020 – Present) |
| **Hands-on AppSec / DevSecOps** | **1–2 years** |
| **Current Role** | Senior Software Engineer — Application Security Engineer (Client: CBRE), Techstar Software Development India Pvt Ltd (Jan 2026 – Present) |
| **Core Tech Stack** | Java, Spring Boot, Spring Security, Microservices, REST APIs, AWS (`EC2`, `IAM`, `S3`, `ECS`), Azure, Linux, Python, Node.js, React/Next.js, AppSec, DevSecOps, Vulnerability Remediation, HashiCorp Vault, Splunk, GitLab CI/CD |
| **Education — 10th** | West Bengal (2013) — **`67%`** |
| **Education — 12th** | West Bengal (2015) — **`67%`** |
| **Education — B.Tech** | **Mechanical Engineering** — JNTUH (2020) — **`6.81 CGPA` / `63.1%`** *(confirmed by user)* |
| **Education — MCA** | IGNOU, Delhi — **`Ongoing (final year)`** *(confirmed by user — NOT completed yet; never claim completed MCA)* |
| **Passport Photo (local)** | `C:\Users\irish\Downloads\passPic.jpeg` *(~125 KB — resize/compress to portal specs before upload)* |
| **Signature File (local)** | `C:\Users\irish\Downloads\signSI.jpeg` *(~39 KB — verify exact portal KB/pixel dimensions before upload)* |
| **Certifications** | CompTIA Security+ *(In Progress — never claim certified)* • Ethical Hacking Training *(Completed Coursework)* |

---

## 2. Target Sectors & Discovery Sources

- **Cybersecurity & IT Govt/R&D:** CERT-In, NIC, NIELIT, C-DAC, STQC, DRDO, ISRO, BEL, ECIL, BARC, NTRO, NeGD, Digital India Corporation (DIC), NFSU, BIS, C-DOT, RailTel, BSNL, any govt IT org.
- **Banking / Insurance IT & Officer:** SBI, IBPS, RBI, PNB, Bank of Baroda, OICL, NIACL, LIC.
- **Central / State:** SSC, UPSC (lateral/IT & general), WBPSC / West Bengal govt IT (WBSETCL, etc.), NCS (`ncs.gov.in`), Employment News.
- **Aggregators (Discovery ONLY):** FreeJobAlert, SarkariResult, IndGovtJobs — **ALWAYS verify on the official `.gov.in` / `.nic.in` / `.org.in` / `.ac.in` portal before preparing or applying!**

---

## 3. Strict Operating Rules

1. **Check eligibility first:** Verify age limit (using exact cutoff date vs DOB `14/07/1997`), degree (**B.Tech Mechanical** vs CS/IT, **MCA status**), category/caste, last date, application fee, and post-qualification experience. **Skip ineligible roles clearly.**
2. **Deduplicate** against `govt_jobs_applied.md` before adding or applying.
3. **Never invent personal/statutory data:** Fill only confirmed standard fields. Never invent category/caste, Aadhaar/PAN, DOB, percentage/conversion formula, or signature/photo specs — ask the user instead.
4. **Never commit secrets/PII to GitHub:** Do **not** store raw Aadhaar, PAN, passwords, OTPs, or payment details in `agent.md`, `memory.md`, or `govt_jobs_applied.md`.
5. **Local Chrome CDP Launch Rule:**
   ```powershell
   & "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --remote-debugging-address=127.0.0.1 --user-data-dir="$env:LOCALAPPDATA\Google\Chrome\JobHuntProfile"
   ```
   Open each official portal in a **separate tab** inside `JobHuntProfile` Chrome (`127.0.0.1:9222`) and **pause** for Sohel to handle **login/OTPs, CAPTCHAs, photo/signature uploads (if exact dimensions needed), and fee payment**.
6. **Never bypass CAPTCHAs / anti-bot gates** and **never ask for passwords, OTPs, or card details in chat**.
7. **Honest status tracking:** Only mark **`Applied`** when the official confirmation / application number appears. Otherwise mark **`Prepared`** (or **`Skipped / Ineligible`**, **`Upcoming`**) with last date, fee, eligibility notes, and official URL.
8. **Git & Memory Sync:** Update `govt_jobs_applied.md` and `memory.md` (**strict limit ≤ 300 lines**), then commit and push to `https://github.com/IRISHREX/GOV_JOB_HUNT_AI.git`.
9. **Reporting Format:** Always provide a summary table: `Organization | Post | Last Date | Fee | Eligibility | Status | Official Link`.
