# Borrowed ideas from existing anti-scam skills (reviewed 2026-12-02)

At the user's request, GitHub was checked for existing well-made anti-scam skill packages. Two relevant ones were read in full. Ideas and structure were borrowed (reworded, localized); text was not copied verbatim except where the license allows adaptation with attribution.

## 1. ai-scam-defense (Cataracks/UnemployedSkills)

- URL: https://github.com/Cataracks/UnemployedSkills/blob/HEAD/skills/ai-scam-defense/SKILL.md
- Scope: AI-powered scams only (voice cloning, deepfake video, AI phishing, fake job offers, AI romance, AI investment). US-centric with a localization table (Canada: Canadian Anti-Fraud Centre).
- Strengths borrowed: (a) the opening safety check, "have you already sent money?" — damage control before classification; (b) a concrete verification protocol per scam type (hang up and call back on a known number, family safe word, ask for an unpredictable action on video); (c) sources listed with verification dates.
- Gaps vs. this catalog: no business-targeted scams (review extortion, fake customers, contract fraud), no offline scams, no Canadian police case releases, no update mechanism.
- License: none stated in the file read; borrow ideas and structure only, do not copy text.

## 2. workplace-antiscam-expert （职场防骗专家） (po-et/workbuddy-skills)

- URL: https://github.com/po-et/workbuddy-skills/blob/HEAD/skills/workplace-antiscam-expert/SKILL.md
- Scope: job-hunting and workplace scams only (upfront fees, paid referrals, training loans, task scams, overseas high-pay traps, impersonated bosses, fake invoices, pyramid schemes, contract traps). Written for mainland China law and hotlines (110, 96110).
- Strengths borrowed: (a) the "一票否决" (one-strike veto) list format; (b) the "十分钟自查四步" (ten-minute self-check: check the entity, match names, reverse-search the pitch, call back to verify); (c) the output contract (conclusion graded 高危/存疑/暂未发现明显异常， judgments tied to checkable features, at most three next steps); (d) the warning against recovery scams as a second-round fraud.
- Gaps vs. this catalog: workplace only, China jurisdiction specifics do not transfer, no business-owner perspective, no case library.
- License: CC BY 4.0 (stated in the repo), so adaptation with attribution is allowed. The adaptations in SKILL.md are reworded and localized, with the source named inline.

## Others found, not used

- CraftOS-dev/craftbot-agent-bundles: influencer fraud detection (marketing niche, needs a paid API).
- LeverCRO/clawback: crypto token/wallet security scanner (niche, API-driven).
- a-51-50/tracabot: Telegram fraud intelligence (niche, tool-based).

## What this catalog has that the others do not

- Five categories covering all scam types, not one niche.
- A business-targeted section built for a moving/delivery company (review extortion, fake customers, contract fraud, supplier account changes).
- Canadian official sources first: CAFC alerts, Toronto/York police releases, court cases, updated monthly by cron (scam-catalog-monthly-update).
- A real case library in references/patterns-research.md (31 patterns, 12 contract-fraud and police cases, researched 2026-12-02).

## Library sweep (2026-12-02, second pass: skills.sh / SkillsMP / ClawHub)

- money-verify (xbuilderlab/cheat-on-money, listed on skills.sh): Chinese anti-scam core for judging side-hustle opportunities with a rubric (hard red lines A1-A6, suspect signals B1-B6), mandatory live web verification, freshness checks, and output as 高危/存疑/可行 plus a "first verification step" and honest income expectations. Borrowed: key numbers must be verified from primary sources, not snippets; stale sources (over ~24 months) count as unverified.
- Call Fraud Shield (CALLE-AI/awesome-phone-call-agents, MIT): post-call transcript analysis for vishing and scam scripts (urgency language, authority impersonation, credential extraction, fear induction), with 8 documented scam archetypes. Signals already covered in this catalog; noted as a reference for phone-scam wording.
- Scam Identification Interceptor (@user_70c2f807/scam-identification, SkillHub): checklist-based risk assessment for suspicious calls, SMS, and links. Similar in spirit to this catalog; community-sourced, not adopted.
- ClawHavoc warning: audits in early 2026 found 341 malicious skills on ClawHub (~12% of the registry), 335 delivering Atomic Stealer via fake "Prerequisites" install steps (Snyk/Koi Security; Antiy CERT counted 1,184 across the registry's history). Skills pulled from libraries must be read in full, including bundled scripts, before installing. Added to SKILL.md as the 恶意技能包 pattern.
