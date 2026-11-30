# Verified Generative AI Prompt & Hallucination Audit Log

**Project:** InternPath AI – Smart Internship Finder for Tier-2/3 Students  
**Reference Evaluation Date:** 2026-11-23  
**Audit Standard:** Human-in-the-Loop (100% cross-verification against `cleaned_internpath_dataset.xlsx` and Power BI / Web App visuals)

---

## Prompt 1 — Deadline Priority Alerts

**Exact Prompt Fed to AI:**
> Using the filtered Power BI table of active internships with `Composite_Match_Score >= 75%` and `Days_To_Deadline <= 3` (Evaluation Date: 2026-11-23), list the top closing roles with their exact `Listing_ID`, `Company`, `Work_Mode`, `Stipend_INR`, and `Days_To_Deadline`, and draft a concise 3-step application priority checklist.

**Verified AI Output & Audit Table:**

| Listing_ID | Role_Title | Company | Location & Mode | Stipend_INR | Days Remaining | Composite Match | Verification Status |
| :--- | :--- | :--- | :--- | ---: | :--- | ---: | :--- |
| `INT-1062` | Strategy & Research Intern | Bengaluru VertexBI | Remote (Pan-India) (Remote) | ₹6,000 | 0 days (2026-11-23) | 100.0% | Verified |
| `INT-1829` | Junior Data Analyst Intern | Lucknow TalentGrid | Remote (Pan-India) (Remote) | ₹11,000 | 0 days (2026-11-23) | 100.0% | Verified |
| `INT-1407` | Operations Analytics Intern | Durgapur Smart Systems | Remote (Pan-India) (Remote) | ₹17,000 | 2 days (2026-11-25) | 100.0% | Verified |
| `INT-1642` | Operations & MIS Intern | Hyderabad QuantEdge | Remote (Pan-India) (Remote) | ₹5,500 | 3 days (2026-11-26) | 100.0% | Verified |
| `INT-1115` | BI & Reporting Intern | Delhi NCR GrowthStack | Guwahati (Hybrid) | ₹17,000 | 2 days (2026-11-25) | 96.2% | Verified |
| `INT-1152` | Brand & Creative Analytics Intern | Bhopal FinServe | Patna (On-site) | ₹11,000 | 0 days (2026-11-23) | 90.2% | Verified |

**Application Priority Checklist:**
1. Submit applications today for all `0 days` remaining roles (`INT-1062`, `INT-1829`) before 11:59 PM IST.
2. Tailor resume bullet points to highlight matching core skills (`Excel`, `SQL`, `Python`, `Market Research`) and verify stipend/work-mode terms.
3. Log submission timestamps so Training & Placement Officers (TPOs) can track callback conversion above the `<5%` baseline.

**Human-in-the-Loop Audit Result:** `Verified` — 100% of Listing IDs, scores, stipends, and deadline windows match `Aggregated_Listings`.

---

## Prompt 2 — Plain-Language Skill-Gap Tips (Data Analytics)

**Exact Prompt Fed to AI:**
> Given the `DA_Skill_Gap_Summary` frequency table below and a Tier-2 Business Analytics student's current toolkit (`Excel`, `SQL`, `Python`, `Canva`, `Market Research`), provide 3 concrete, plain-language upskilling tips prioritized by missing skill frequency.

**Grounded Input Frequencies (`DA_Skill_Gap_Summary`):**

| Missing Skill | DA Listings Requiring Skill | Share of DA Listings | Priority | Verification Status |
| :--- | ---: | ---: | :--- | :--- |
| Tableau | 69 | 24.7% | High | Verified |
| A/B Testing | 68 | 24.4% | High | Verified |
| Google Analytics | 67 | 24.0% | High | Verified |
| DAX | 66 | 23.7% | High | Verified |
| Statistics | 64 | 22.9% | High | Verified |

**Verified AI Output (3 Plain-Language Upskilling Tips):**
1. **Master `Tableau` (69 DA listings, 24.7%):** Build one interactive public dashboard using your existing Excel/SQL datasets so recruiters can verify BI visualization readiness immediately.
2. **Practice `A/B Testing` (68 DA listings, 24.4%):** Run a mini hypothesis test in Python or Excel on a marketing conversion dataset and document the p-value and business takeaway in a 1-page case study.
3. **Add `Google Analytics` & `DAX` (67 and 66 DA listings):** Complete a 4-hour guided lab on web traffic attribution and DAX calculated measures to convert Moderate Match (50–74%) roles into High Match (≥75%) applications.

**Human-in-the-Loop Audit Result:** `Verified` — Zero hallucinated skills or counts; every frequency matches `DA_Skill_Gap_Summary` 100%.
