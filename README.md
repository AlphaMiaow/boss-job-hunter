# boss-job-hunter

An AI-agent Skill that automates daily job screening and application on BOSS直聘 (zhipin.com), one of China's largest recruiting platforms — tailored to a personal job-seeking profile.

## What it does

Given a candidate's online resume, the Skill runs a fully automated daily pipeline:

1. **Profile extraction** — reads the user's online resume and distills a skill profile (no naive keyword matching).
2. **Multi-city search** — searches job categories (operations, product, marketing, project management, business, service roles, plus management-trainee / campus / internship tracks) across tiered city quotas (Shanghai / Hangzhou & Suzhou / Shenzhen·Guangzhou·Beijing / rotating fourth-tier cities).
3. **Hard filtering** — salary floor & salary-consistency check, title-bait detection, hollow-JD detection, real-estate-agency exclusion, labor-law violation screening, state-owned enterprise physical-exam rules, English requirement grading, driver-license equivalence.
4. **Company due diligence (six-step)** — gray-business detection, registration-vs-business consistency, social-insurance headcount cross-validation, registered-capital floor, paid-in capital verification (via Tianyancha / gsxt.gov.cn), and company-age checks — designed to filter out shell companies, impersonators, and scams without harming genuine small businesses.
5. **Competitiveness gating** — reads the platform's per-job competitiveness report and applies rank thresholds.
6. **Reputation check** — multi-keyword Xiaohongshu sentiment scan with anti-clickbait rules (no emotional keywords, body-text + image verification, layoff-type discrimination, WLB bonus).
7. **One-click apply** — clicks "立即沟通" only; no messages, no further actions, with anti-risk-control pacing and a daily cap.
8. **Markdown report** — per-city distribution, match scores, skip reasons, and rotation state for the next run.

## Why it exists

Job boards are noisy: bait titles, hollow JDs, shell companies with fake headcounts, and KPI-driven interview farming. This Skill encodes a personal anti-scam rulebook (20+ rules) so that every delivered job has passed the same rigorous, auditable checks — and every skip is documented.

## Tech notes

- Runs inside Kimi Work (Daimon) as a Skill (`boss-job-hunter-SKILL.md`).
- Drives the user's real browser via Kimi WebBridge (uses the existing login session; aborts on captcha/risk control instead of bypassing).
- Reads obfuscated salaries by capturing the platform's `wapi/zpgeek/search/joblist.json` responses instead of parsing icon-font-garbled DOM text.
- Company verification via Tianyancha / the National Enterprise Credit Information Publicity System; sentiment via Xiaohongshu search.

## Usage

Trigger with natural language, e.g. "跑一下求职流程" or "今天帮我投岗位". The Skill executes end-to-end and saves a `投递报告-YYYY-MM-DD.md` report to the workspace.

## Disclaimer

Personal-use automation for the owner's own job search. It respects platform rules: no captcha bypassing, no mass messaging, conservative request pacing, and a hard daily application cap. Use at your own discretion.
