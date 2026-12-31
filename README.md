<div align="center">

# Hi, I'm Yassine 👋

### Cybersecurity — Blue Team · Red Team · Cloud · DevSecOps

I don't build tools in isolation. I build a **system**: nine projects that cover the whole
defense lifecycle and link to each other — prevention closes the doors, detection catches
what gets through, the SOC responds, and the red team proves it all holds.

Everything is **public, tested, CI-green, and runnable in under a minute** — no account needed.

<img src="assets/portfolio.svg" alt="A security portfolio of nine projects across the defense lifecycle: prevention (BreachGate, DevSecOps-Pipeline, Cloud-Guard), attack (Red-Team-Lab against the Active Directory lab), detection (Detection-Lab, Cloud-SOC, Phishing-Analyzer) and response (SOC)." width="960">

</div>

---

## 🧩 The portfolio

### 🛡️ Prevent — stop it before it happens
| Project | What it does | Why it matters |
|---|---|---|
| 🚀 [**BreachGate**](https://github.com/Yassinewex/BreachGate) | Attacks your **running app** like a hacker across **12 OWASP-mapped checks** (SQLi, XSS, IDOR, price tampering, prompt injection…) and returns a **SHIP / DON'T-SHIP** verdict | Finds the open doors *before* the app goes live — the dynamic (DAST) test that complements the static ones below |
| 🔐 [**DevSecOps-Pipeline**](https://github.com/Yassinewex/DevSecOps-Pipeline) | Runs Gitleaks, Semgrep, Trivy & pip-audit on every push, merges the findings and **blocks a vulnerable build** | Catches secrets, injection, vulnerable deps and insecure containers before release — maps each to **NIS2 / ISO 27001 / OWASP** |
| 🔒 [**Cloud-Guard**](https://github.com/Yassinewex/Cloud-Guard) | Scans an Azure config for misconfigurations (CSPM) and outputs the **Terraform fix** | Closes open storage, open RDP, MFA-off *before* an attacker finds them |

### 🎯 Attack — test the defense
| Project | What it does | Why it matters |
|---|---|---|
| 🎯 [**Red-Team-Lab**](https://github.com/Yassinewex/Red-Team-Lab) | Attacks a lab Active Directory across **6 phases / 19 steps**, each tied to **MITRE ATT&CK**, and measures what the blue side catches | Proves the defense with honest numbers: **13/19 caught, 6 blind spots** |
| 🏢 [**Active-Directory lab**](https://github.com/Yassinewex/Active-Directory-IIS-Lab) | A Windows AD + IIS domain to attack and defend | The target the whole portfolio is tested against |

### 🔎 Detect — catch what gets through
| Project | What it does | Why it matters |
|---|---|---|
| 🔎 [**Detection-Lab**](https://github.com/Yassinewex/Detection-Lab) | Windows **Sigma** detection rules, tested against real attack samples | The rules the red team is measured against |
| ☁️ [**Cloud-SOC**](https://github.com/Yassinewex/Cloud-SOC) | **87 KQL rules** in Microsoft Sentinel for Azure / Entra / M365 | Detection moved to the cloud, where the logs actually are |
| 🎣 [**Phishing-Analyzer**](https://github.com/Yassinewex/Phishing-Analyzer) | Reads a suspicious email and names the bad sender and link | Catches the email that starts most attacks |

### 🚨 Respond — triage & investigate
| Project | What it does | Why it matters |
|---|---|---|
| 🛡️ [**SOC**](https://github.com/Yassinewex/SOC) | A platform (Flask / Postgres) where every alert lands for triage | Where detection turns into a decision |

---

## 🔁 How they connect

```
BreachGate           ┐
DevSecOps-Pipeline  ┤                       the app, code & cloud are hardened first
Cloud-Guard         ┘──► if a door is left open ──►  Cloud-SOC / Detection-Lab  ──►  SOC
                                                     catch the attack in the logs    triage
        ▲                                                                              │
        └──────────────  Red-Team-Lab attacks the AD lab to prove it holds  ◄──────────┘
```

**Prevention first, detection as the safety net, response at the end — and a red team to keep them honest.**

---

## 🧠 What I work with

**Blue:** SIEM (Microsoft Sentinel / KQL), Sigma, SOC tooling, detection engineering, phishing analysis
**Red:** MITRE ATT&CK, Active Directory attack paths, purple-team measurement
**Cloud:** Azure / Entra / M365, CSPM, CIS Azure Benchmark, Terraform
**DevSecOps:** CI/CD security gates, SAST, SCA, secret & container scanning
**Compliance:** NIS2, ISO/IEC 27001, OWASP Top 10
**Build:** Python · GitHub Actions · tested, reproducible projects

---

<div align="center">

*Every project above is public and green. Click any of them to see the code, the tests, and the numbers.*

</div>
