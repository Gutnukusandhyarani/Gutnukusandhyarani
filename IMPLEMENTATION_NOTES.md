# Implementation and verification notes

## Target account and repository access

- Intended profile owner: `Gutnukusandhyarani` (Sandhya Rani Guntuku).
- Do not use the connected primary account `venkat5203` for this profile.
- Public project repositories `Gutnukusandhyarani/SentinelOps` and `Gutnukusandhyarani/SigmaForge` were inspected.
- The conventional profile README repository `Gutnukusandhyarani/Gutnukusandhyarani` returned 404 through the available GitHub connection. Its presence or absence could not be conclusively established.
- The GitHub connection could read Sandhya's public projects but did not have push permission. The connected Desktop Commander device was offline.
- Consequently, the original local profile README, local assets, existing PGP/GPG public key, and complete existing repository diff could not be inspected or modified. This is an import-ready local patch, not a direct repository edit.

## Source of truth

The user-uploaded file `Sandhyarani_Guntuku_Resume(2).pdf` (04 Dec 2026) is the source of truth for the identity positioning, experience, skills, certifications and education in this package.

Relevant resume facts used:
- LTM (LTIMINDTREE), SOC Analyst, Aug 2025–Nov 2026.
- LTM (LTIMINDTREE), Software Engineer – Technical Support, Aug 2024–Jul 2025.
- Amazon, GO-AI Associate, Oct 2023–Jan 2024.
- Google Cybersecurity Certificate (Google, Oct 2026).
- AI-Powered Cybersecurity Certification (Frontlines Edutech, Aug 2026).
- Introduction to Cybersecurity (Cisco Networking Academy).
- B.Tech, Electronics and Communication Engineering, Gokaraju Ranga Raju Institute of Engineering and Technology, 2023.

Project descriptions and repository/dashboard links were cross-checked against the public SentinelOps and SigmaForge README files and portfolio status materials.

## Claim boundaries applied

- The hero and summary use the resume's SOC Analyst / Incident Response / Cloud Security positioning.
- The LTM SOC Analyst role is dated Aug 2025–Nov 2026, exactly as shown in the uploaded resume. It is not described as a current role because the listed end date has passed.
- Technical Support and Amazon work are separate roles with their own date ranges.
- No `3+ years` tenure claim is made because the resume does not state that total and its dated roles do not justify asserting 3+ years of SOC employment.
- Tools and security practices are limited to resume-listed terms. Tool listing does not imply production deployment where the resume describes lab or working knowledge.
- SentinelOps is described as a portfolio/lab project; its 12 passing tests are local tests, not SOC or production performance metrics.
- SigmaForge's 6 rules, 8 regression cases and 11 unit tests are validation evidence, not live SIEM detections.
- No CTF rankings, CVEs, MTTD/MTTR, professional alert volumes, production incident counts, or third-party statistics are claimed.
- The Cisco credential ID from the resume is intentionally omitted from the public README.

## Privacy and OPSEC

- The public README and SVGs intentionally omit phone number, personal email, street address, credential ID, customer/client names, corporate IPs, internal hostnames, API tokens, secrets and private keys.
- No employer-confidential telemetry is included.
- The employer name appears only as listed in the user-provided resume.
- No PGP/GPG key is included because the original profile repository could not be inspected. Preserve an existing **public** PGP/GPG key block manually when merging this patch. Never add a private key.

## Files in this patch

- `README.md`
- `assets/sandhya-soc-hero.svg`
- `assets/sandhya-soc-footer.svg`
- `IMPLEMENTATION_NOTES.md`
- `PREVIEW_AND_PUBLISH.md`

## Validation

After copying into the intended local profile clone:
1. Parse both SVG files as XML.
2. Confirm README-relative image paths `assets/sandhya-soc-hero.svg` and `assets/sandhya-soc-footer.svg` exist.
3. Review the entire diff for older content that must be preserved, especially any public PGP/GPG key.
4. Preview the README on GitHub at desktop and narrow/mobile widths.
5. Re-check public links before publication.
