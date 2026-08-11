# boss-job-hunter

An AI-agent Skill that automates daily job screening and application on BOSS直聘 (zhipin.com), one of China's largest recruiting platforms — tailored to a personal job-seeking profile.

> **⚠️ Read this first**
>
> **This Skill is written in Simplified Chinese (简体中文)** — you will need to read Chinese (or use translation) to edit it.
>
> **It is also deeply personalized.** It encodes one specific person's job-seeking profile: an MBA fresh graduate based in Shanghai, with 5 years of project-management experience, a salary floor of ¥6,000, specific city preferences, and personal constraints (English level, driver's license class, industry exclusions). **Do not expect it to work for you out of the box — treat it as a framework and customize it before use.**

## Customization guide

The Skill file (`boss-job-hunter-SKILL.md`) is organized into self-contained rule blocks. To adapt it for yourself, edit the following in order:

1. **Job categories & city tiers** (Section 2 / 城市配额制) — replace the job-category list and the city quota table with your own target roles and preferred cities (city codes for zhipin.com are listed at the bottom of the file).
2. **Your profile assumptions** — the Skill evaluates jobs against a resume profile it reads live from your own BOSS直聘 account, but several hard-coded personal facts are embedded: expected salary floor (薪资), English proficiency (语言要求分级处理), driver's license (驾照要求处理), degree & major priorities (JD 指定专业优先级), and work-style preferences (服务类岗位, 羽毛球/体育行业优先). Search for these block titles and rewrite them to match your own background.
3. **Exclusion lists** (公司层面排除 / 岗位层面排除) — industry exclusions (insurance, real-estate agency, gray-area businesses), title-bait patterns, and labor-law red flags. These are largely reusable as-is, but review them against your own red lines.
4. **Thresholds** — competitiveness-rank cutoffs (竞争力排名投递阈值), match-score tiers (匹配度评估), and company-verification cutoffs (registered capital, paid-in ratio, social-insurance headcount, company age in 企业资质分层). The shipped values were tuned through real test runs to balance scam-filtering vs. false positives; start with them, then adjust based on your own reports.
5. **Daily cap & report format** (Sections 4–5) — the default cap is 50 applications/day with a Markdown report; adjust to your comfort level and the platform's risk-control sensitivity.

The anti-scam verification pipeline (six-step company due diligence, reputation check, competitiveness gating) is profile-agnostic and can be kept unchanged.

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
