# Job Quest 🎮 · level up your job hunt

Job hunting is a grind, so I turned it into a game. Load your resume, see which skills it shows and how hiring software (ATS) is likely to read it, then get real job listings ranked by how well you fit. Every step earns XP 😄

**[Play it live →](https://harshini-mitra.github.io/Job-Finder/)**

> 🚧 **Still in progress.** It works end to end, and I keep adding to it.

![Job Quest intro](docs/screenshots/intro.webp)

## How it works
1. **Level 01 · Create your character.** Paste your resume, or drop a PDF, DOCX or TXT file. PDFs are read with pdf.js and Word files with mammoth.js, right in your browser.
2. **Level 02 · Skill scan.** Your resume is checked against a dictionary of about 170 skills and job titles, including common alternative spellings. Each group of skills has a weight, so specific, hard-to-fake skills count for more than soft skills or job titles. You also get an approximate **ATS score** out of 100: 50 points for keyword match, 10 for job-title match and 40 for resume format (sections, bullets with numbers, length).
3. **Level 03 · Quest board.** Live listings come from free public job APIs, and each one gets a **fit %**: the share of the skills that posting mentions that your resume also shows. Every quest comes with tips for tailoring your resume to that role, and links to the original posting.
4. **Level 04 · Boss fight.** Track your applications in the quest log, collect achievements, and train in the arcade: **Power Words** (spot strong resume phrases and dodge clichés) and **Interview Boss** (pick the strongest interview answer and learn why it works).

![Loading a resume](docs/screenshots/load-resume.webp)

## Where the jobs come from
| Region | Sources |
|---|---|
| **Australia** | [Jobicy](https://jobicy.com) (remote roles open to people in Australia), plus on-site Australian jobs from [Adzuna](https://www.adzuna.com.au) once an Adzuna key is added |
| **Europe & remote** | [Arbeitnow](https://www.arbeitnow.com) |
| **Everywhere** | All of the above |

## Privacy
Your resume never leaves your browser. It's scanned locally and never uploaded or stored. Only your game progress (XP, achievements, quest log) is saved, in your own browser's local storage.

## Limitations
- The free job sources lean towards tech, data and business roles, so match quality varies by field.
- Matching is keyword-based, not AI: it's transparent and private, but it doesn't understand meaning the way a language model would.
- The ATS score is an estimate. Real applicant-tracking systems differ.
- Scanned (image-only) PDFs can't be read, so paste the text for those.
- On-site Australian jobs need a free Adzuna API key ([developer.adzuna.com](https://developer.adzuna.com)), which isn't switched on yet.

## What's next
- Switch on Adzuna for on-site jobs in Sydney, Melbourne and other cities
- Smarter matching that understands related skills (e.g. "dashboards" ↔ "Power BI")
- More arcade games and achievements

## Built with
JavaScript, HTML and CSS (one file, no framework) · pdf.js · mammoth.js · the Jobicy, Arbeitnow and Adzuna APIs · local storage · GitHub Pages.

## Run it yourself
It's a single static page:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

---

Made by **Harshini Mitra** · [my interactive resume](https://harshini-mitra.github.io/Resume/) · [LinkedIn](https://linkedin.com/in/harshini-girish-mitra-41402b280)
