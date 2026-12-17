# Disrupting the Use of Claude in a Deceptive Recruitment Operation for Russia's War in Ukraine
# URL: https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia
# Date: 2026-12-15
# Source: Anthropic News

Category: Security / Threat Intelligence
Topics: Threat intelligence, limits on abuse, safeguards, partnerships, national security

## Summary

Anthropic, OpenAI, and Meta each detected and disrupted parts of a network that deceptively recruited foreign nationals into Russia's Armed Forces. This report covers how the network used Claude.

Anthropic's automated systems flagged one account in September 2026. Investigators linked it to at least 12 accounts and an operation of at least 52 people, run through a Moscow software company serving as a front for recruitment.

## Operation Details

- **Targets:** Economically vulnerable job seekers in Zimbabwe, DR Congo, Ecuador, and other countries
- **Lure:** Noncombat jobs with large one-time and monthly payments (one-time payment was never meant to be paid in full; recruits were intended for combat roles)
- **Claude's role:** Mainly back office — building a recruitment CRM, drafting recruiter scripts, creating a tracking app with surveillance capabilities, planning travel routes, payroll, and reports
- **Refused requests:** Falsifying bank statements, creating fake guarantee letters
- **Fake news sites:** Network ran fake news sites promoting pro-Russian narratives in African audiences (legitimacy-building + recruitment pool)
- **Detection evasion:** Rotating ad accounts, proxies, anti-detect browsers, rebranding from OneClickVisa to ReloCare

## Outcomes

- ~190 people entered the pipeline in September 2026
- At least 15 were recorded as arriving in Russia
- One recorded as enlisted

## Response

- Anthropic banned the accounts
- Shared indicators with other platforms and authorities
- Built new detection methods
- Created dedicated policy and review process for deceptive recruitment
- Meta removed the network
- Report calls for coordinated industry and government responses

Report includes downloadable indicators of compromise and a YARA rule.
