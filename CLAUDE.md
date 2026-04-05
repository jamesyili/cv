# CV Repository

This repo contains CVs/resumes for **James Li** and **Fan Jiang** (his wife). The primary goal is to make updating CVs conversational — the user describes what happened, and Claude drafts polished CV content.

## Repository Structure

```
cv/
  james/
    JamesLiCV.tex        # LaTeX source (primary file to edit)
    JamesLiCV.pdf        # Compiled PDF
    JamesLiCV2024.pdf    # 2024 snapshot
    JamesLiCV2025.pdf    # 2025 snapshot
  fan/
    (to be created)
```

## How to Update a CV

When the user wants to update their CV, follow this interactive process:

### Step 1: Ask Discovery Questions (One at a Time)

Don't ask all questions at once. Start with the most important one, then follow up based on answers. Pick from:

- **What changed?** New role, promotion, company change, new project, new skill?
- **What did you accomplish?** What was the outcome or result? What improved?
- **How big was the impact?** Numbers, percentages, dollar amounts, users affected, team size, timeline
- **What was the challenge?** What made this hard or noteworthy?
- **What tools/technologies did you use?** Specific tech stack, frameworks, methodologies
- **Who was the audience?** Stakeholders, customers, leadership — helps calibrate scope language
- **Is this replacing an existing entry or adding a new one?**
- **Are you targeting a specific role or company?** (for tailoring)

### Step 2: Draft Achievement Bullets

Use the **XYZ formula**: "Accomplished [X] as measured by [Y], by doing [Z]."

Rules for writing bullets:
- **Lead with a strong action verb**: Spearheaded, Architected, Optimized, Launched, Reduced, Grew, Designed, Built, Led, Delivered, Automated, Scaled, Migrated, Mentored, Negotiated
- **Quantify everything possible**: percentages, dollar amounts, user counts, time saved, team size, scale
- **Show impact, not responsibilities**: "Led 8-person team delivering $3M platform migration 2 weeks early" not "Led a team"
- **Be specific about technology and methods**: Name the actual tools, languages, and frameworks
- **Use past tense for previous roles, present tense for current role**
- **Vary action verbs** — never start two consecutive bullets with the same word
- **Keep bullets to 1-2 lines** — concise and scannable
- **Order bullets by impact**, most impressive first

When exact numbers aren't available, quantify through scope: "across 3 business units," "for Fortune 500 client," "processing 10M+ daily events."

### Step 3: Present Options and Iterate

- Show the user 2-3 bullet variations (punchier vs more detailed)
- Ask if anything is missing, overstated, or understated
- Refine until they're satisfied before editing the .tex file

## LaTeX Template Reference

The CV uses a custom LaTeX template (based on Theodore P. Pavlic's template). Key commands:

```latex
% Section heading (appears as marginal note)
\section{Section Name}

% Employer entry
\href{URL}{\textbf{Company Name}}
\hfill \textit{Title} \hfill Date Range

% Bullet list structure
\begin{outerlist}
\item[]
\begin{innerlist}
\item Bullet point text here
\end{innerlist}
\end{outerlist}

% Space between entries
\halfblankline

% Publications (use bibsection)
\begin{bibsection}
\item Author. Title. \emph{Venue, Year.}
\end{bibsection}
```

Important LaTeX notes:
- Escape `&` as `\&` in text
- Escape `%` as `\%`
- Escape `#` as `\#`
- Use `\href{URL}{text}` for hyperlinks
- Use `\emph{text}` for italics
- Use `\textbf{text}` for bold
- Compile with `pdflatex james/JamesLiCV.tex` (run twice for page numbers)

## Resume Best Practices to Follow

### Structure (in order)
1. Contact Information (name, phone, email, LinkedIn, location — city/state only)
2. Professional Summary (2-4 sentences; value-driven, keyword-rich — optional but recommended)
3. Skills / Core Competencies (categorized: Technical, Domain, Tools)
4. Work Experience (reverse chronological; 3-6 bullets per role)
5. Education
6. Optional: Publications, Certifications, Projects, Languages, Awards

### What Makes a Great Resume
- **Achievements over responsibilities** — always ask "so what?" and "what improved?"
- **Tailored to the target role** — mirror keywords from job descriptions
- **Concise** — 1-2 pages for industry; longer for academia
- **Scannable** — recruiters spend 6-7 seconds on initial scan; put the best stuff first
- **ATS-friendly** — standard section headings, no images/tables in body, include both acronyms and full terms ("Machine Learning (ML)")

### Common Mistakes to Avoid
- Listing duties instead of achievements
- Starting bullets with "Responsible for" or "Assisted with"
- Vague claims without evidence ("excellent communicator")
- Outdated or irrelevant experience (stick to last 10-15 years for industry)
- Inconsistent formatting (dates, punctuation, capitalization)
- Keyword stuffing — integrate terms naturally within achievement context

### For Tech Roles Specifically
- Include GitHub/portfolio links
- Name specific tech stacks, not just categories
- Quantify system performance: latency, throughput, uptime, scale
- Mention team size and scope of ownership
- Highlight cross-functional collaboration and mentorship

## Fan Jiang's CV

Fan's CV has not been created yet. When setting it up:
1. Ask about her current role, industry, and career stage
2. Ask what format she prefers (can reuse the LaTeX template or create a new one)
3. Follow the same discovery question process as above
4. Create the appropriate file in the `fan/` directory

## Compilation

```bash
cd james && pdflatex JamesLiCV.tex && pdflatex JamesLiCV.tex
```

Run twice to resolve page number references. Build artifacts (.aux, .log, .out, .synctex.gz) can be ignored.

## Important Notes

- The current .tex file was last substantively updated around October 2015 (Facebook entry). The 2024 and 2025 PDFs exist but there is no corresponding updated .tex source — ask the user about the gap.
- When making updates, always read the current .tex file first to understand the latest state.
- Preserve the existing LaTeX template structure and formatting conventions.
- Back up the current PDF before recompiling after major changes.
- Never remove or overwrite content without explicit user confirmation.
