# 30-Day Cyber Insurance Renewal Prep Playbook

A practical countdown for preparing a cyber insurance renewal (or a first application). Track each control in [`underwriter-controls-checklist.csv`](underwriter-controls-checklist.csv).

> **Disclaimer:** Operational readiness template only. Not licensed insurance, a broker or underwriting service, or legal advice. Insurers set their own requirements and make coverage decisions. Have a qualified broker or advisor review anything you are unsure about.

## Days 30–26: Gather last year's paperwork
- [ ] Find last year's application, policy, endorsements and any subjectivities or conditions
- [ ] Ask your broker for the renewal application and the renewal date
- [ ] Note any changes since last year: headcount, revenue, new products, cloud migrations, acquisitions, remote access changes
- [ ] Note any security incidents, claims or near misses in the past year
- [ ] Get a baseline with the free [Cyber Insurance Readiness Score Calculator](https://mightypi0301-netizen.github.io/trustsheet/cyber-insurance-score-calculator.html)

## Days 25–20: Verify the critical controls
- [ ] MFA on email, remote access, administrator and cloud console access: export policy settings
- [ ] Backups: confirm schedule, confirm at least one immutable or offline copy, run a restore test and record it
- [ ] EDR: confirm coverage on servers and endpoints from the console report; confirm who monitors alerts
- [ ] Privileged access: inventory admin accounts, remove stale or standing admin rights where possible
- [ ] Offboarding: reconcile leavers against active accounts

## Days 19–14: Check the supporting controls
- [ ] Patching timeframes defined and tracked; internet-facing systems prioritized
- [ ] Vulnerability scans run recently, findings tracked to closure
- [ ] End-of-support systems identified, replaced or isolated with compensating controls
- [ ] Central logging in place with retention and alert review
- [ ] SPF, DKIM and DMARC checked for all sending domains
- [ ] Full-disk encryption on laptops; encryption at rest and in transit confirmed
- [ ] Network segmentation between critical systems, backups and user networks reviewed

## Days 13–9: People, plans and vendors
- [ ] Incident response plan current, with roles, contacts and notification steps (insurer, legal, customers)
- [ ] Tabletop exercise run (ransomware or business email compromise) with attendance and follow-ups recorded
- [ ] Security awareness and phishing training completed; simulations recorded
- [ ] Critical vendor inventory current, with security reviews
- [ ] Payment and bank-detail change verification procedure confirmed
- [ ] Security policies approved and reviewed

## Days 8–4: Close gaps and organize evidence
- [ ] List every gap from the tracker with an owner and target date
- [ ] Open an issue for each gap using the **Underwriter control gap** template
- [ ] Fix quick wins first (MFA coverage, backup immutability, restore test)
- [ ] Put evidence for completed controls into one access-controlled folder
- [ ] Draft answers to the renewal application and check each against evidence

## Days 3–1: Review and submit
- [ ] Review answers with leadership and, if applicable, your broker
- [ ] Make sure answers are accurate, consistent and match the evidence
- [ ] Record any planned improvements with realistic dates rather than overstating controls
- [ ] Submit before the deadline and keep a copy of what was submitted
- [ ] Save the evidence folder for the next renewal

## After renewal
- [ ] Track any conditions or subjectivities from the insurer to completion
- [ ] Keep recurring evidence (restore tests, scans, training, access reviews) up to date
- [ ] Re-run the readiness score quarterly

---

Want the full toolkit? See the [Cyber Insurance Readiness & Application Kit, Solo ($99)](https://mightybyte.gumroad.com/l/cyber-insurance-readiness-solo) or [Team & vCISO ($249)](https://mightybyte.gumroad.com/l/cyber-insurance-readiness-team). Readiness templates, not insurance or underwriting advice.
