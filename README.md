# InternPath AI — Live Internships, Jobs, ATS Resume Builder & RAG Copilot

An end-to-end career platform for Tier-2 and Tier-3 undergraduate students featuring a live cross-platform **Internships & Jobs Aggregator** (with direct Apply links), a **JD-Tailored ATS Resume Builder & Live ATS Score Checker**, weighted skill matching, and an embedded **Hybrid RAG Copilot** (aligned with **UN SDG 8** and **UN SDG 5**).

## Repository Architecture

```text
InternPath_AI_Project/
├── app/
│   └── InternPath_AI_App.html                 # Interactive Platform + ATS Resume Builder + Live Jobs + RAG Copilot
├── data/
│   ├── raw_internship_listings.csv            # 1,050 raw multi-channel postings
│   ├── student_survey_summary_n45.csv         # Anonymised n=45 Tier-2/3 student survey
│   └── cleaned_internpath_dataset.xlsx        # 3-sheet cleaned & scored dataset
├── notebooks/
│   └── skill_location_matching.ipynb          # Python/Pandas ETL & composite scoring workflow
├── docs/
│   └── verified_ai_prompt_log.md              # Human-in-the-Loop verified AI prompts & audit log
└── README.md
```

## Core Platform Capabilities
- **Live Cross-Platform Internships & Jobs Feed:** Syncs real-time remote jobs from public boards (Remotive & Arbeitnow) alongside LinkedIn, Internshala, Naukri, Indeed, Wellfound, and campus channels—every listing includes a direct **Apply Link** and an external opening ingestion form.
- **ATS Resume Builder & Live ATS Score Checker:** Paste any Job Description (or auto-load one from any listing) to get an instant 0–100% ATS score, matched vs. missing keyword chips, and a clean single-column ATS-safe resume ready for Print/PDF or `.txt` download.
- **Hybrid RAG Copilot:** Indexed over all active internships, live jobs, your current ATS score, and the n=45 student survey benchmarks (84.4% missed deadlines, 76.0% female Remote/Hybrid preference, 3.1% avg response rate).

## Quick Start
1. Double-click `app/InternPath_AI_App.html` in any modern browser.
2. Click **Sync Live Web Jobs** on the **Live Jobs & Feed** tab to pull fresh remote openings, or open **ATS Resume & Score** to tailor your resume to any JD.
