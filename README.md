# Cyber Insurance Readiness Checklist Template

A free, practical **cyber insurance application and renewal readiness checklist** for small teams, founders, IT leads and vCISOs. Find gaps in MFA, backups, endpoint protection, incident response, privileged access and vendor risk **before** you fill in an application or renewal, and keep the evidence to back up every answer.

- ✅ 18-row underwriter readiness tracker (CSV, opens in Excel, Google Sheets or Numbers)
- ✅ **30-day renewal prep playbook**
- ✅ GitHub **issue template** for tracking control gaps to closure
- ✅ MIT licensed, private-repo friendly, nothing to install

> **Disclaimer:** This repository is an operational readiness template. It is **not** licensed insurance, an insurance policy, a broker or underwriting service, or legal advice. Each insurer uses its own application and criteria, and coverage, pricing and terms are decided by the insurer. Answer every application question accurately.

## Use this template

1. Click **Use this template** → **Create a new repository** (choose **Private** if it will hold details about your security posture).
2. Open [`checklists/underwriter-controls-checklist.csv`](checklists/underwriter-controls-checklist.csv) and set `current_status`, `owner`, `evidence_path` and `notes` for each row.
3. If you are renewing, follow the [`checklists/renewal-prep-guide.md`](checklists/renewal-prep-guide.md) 30-day playbook.
4. Open an issue from the **Underwriter control gap** template for every gap, with an owner and target date.
5. Gather evidence for completed items in one access-controlled folder so application answers can be supported.

Suggested status values: `Not started` · `In progress` · `In place` · `Evidence collected` · `N/A`.

## Top 15 underwriter controls

Controls that cyber insurance applications commonly ask about. Priority reflects how often a control is a focus of applications; each insurer decides its own requirements.

| # | Area | Control | Priority |
| --- | --- | --- | --- |
| 1 | Identity & access | MFA enforced for email, remote access (VPN / remote desktop) and administrator or cloud console access | Critical |
| 2 | Endpoint protection | EDR or equivalent managed endpoint protection on servers and workstations, with alerts monitored | Critical |
| 3 | Backups & resilience | Automated backups, at least one immutable or offline copy, restores tested | Critical |
| 4 | Governance | Security policies documented, approved by management, reviewed periodically, with an accountable owner | High |
| 5 | Vulnerability management | Security patches for critical and internet-facing systems applied within defined timeframes | High |
| 6 | Incident response | Written incident response plan with named roles and contacts, exercised with a tabletop | High |
| 7 | Identity & access | Privileged access limited; elevation approved or time-bound and logged | High |
| 8 | Detection & monitoring | Security logs from key systems collected centrally, retained and reviewed or alerted on | High |
| 9 | Vulnerability management | Regular internal and external vulnerability scans, findings remediated | Medium |
| 10 | Email security | SPF, DKIM and DMARC configured, with DMARC enforcement where possible | Medium |
| 11 | People | Security awareness and phishing training, with periodic phishing simulations | Medium |
| 12 | Third-party risk | Critical vendors inventoried and reviewed; payment changes verified through a second channel | Medium |
| 13 | Network security | Critical systems and backups segmented from user networks; remote access protected | Medium |
| 14 | Data protection | Sensitive data encrypted at rest (including laptops and backups) and in transit | Medium |
| 15 | Vulnerability management | No exposed end-of-life or end-of-support systems, or documented compensating controls | Medium |

## Free interactive tools

- 🧮 [Cyber Insurance Readiness Score Calculator](https://mightypi0301-netizen.github.io/trustsheet/cyber-insurance-score-calculator.html): answer 15 common underwriter questions → instant 0–100 readiness score, tier and prioritized gaps (runs in your browser)
- 📋 [Cyber Insurance Readiness Checklist (interactive)](https://mightypi0301-netizen.github.io/trustsheet/cyber-insurance-readiness-checklist.html)
- 🛠️ [TrustSheet Workbench](https://mightypi0301-netizen.github.io/trustsheet/workbench.html): free, local-first browser tool that drafts security questionnaire answers from a 10-control sample library, with a citation on every answer

## Get application-ready faster: Cyber Insurance Readiness & Application Kit

The paid kit adds a larger underwriting control library, an offline workbench with a readiness score and gap alerts, a CLI that produces a remediation plan, and templates such as incident response plans and tabletop exercise scripts. One-time purchase, runs offline.

| Edition | Best for | Price | Link |
| --- | --- | --- | --- |
| Solo & Startup | One company preparing an application or renewal | $99 one-time | [Get Solo](https://mightybyte.gumroad.com/l/cyber-insurance-readiness-solo) |
| Team, vCISO & Agency | Advisors preparing applications for multiple clients | $249 one-time | [Get Team & vCISO](https://mightybyte.gumroad.com/l/cyber-insurance-readiness-team) |

## Repository layout

```
.
├── README.md
├── LICENSE
├── checklists/
│   ├── underwriter-controls-checklist.csv
│   └── renewal-prep-guide.md
└── .github/
    └── ISSUE_TEMPLATE/
        └── control-gap.md
```

## Contributing

Issues and pull requests that improve clarity are welcome. Please do not commit confidential security details to a public repository.

## License

[MIT](LICENSE) © 2026 MightyByte. Operational templates only; not insurance, underwriting, broker or legal advice.
