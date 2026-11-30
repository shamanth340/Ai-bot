AI Job & Resume Architect
A prompt-driven ChatGPT/Codex workflow for evidence-based resume tailoring, job matching, ATS compatibility assessment, and personalized cover letters.
Overview
This project acts as an AI application architect and technical recruiter. It compares job requirements against a candidate's verified experience and produces targeted application materials without inventing skills, achievements, or metrics.
Features
Job description and keyword analysis
Four-row fit-gap analysis with weighted match scoring
Experience verification and application-specific editing permissions
ATS-friendly resume bullets using the X-Y-Z accomplishment formula
ATS Simulator v2.7.0 — an internal scoring rubric
Tailored cover letters limited to 275 words
Live job discovery targeting roles with at least 80% match, posted within the last 24 hours
Final factual accuracy and formatting checks
Getting started
Create a ChatGPT project or open a Codex workspace.
Add Job_Instructions.txt to the project instructions. For Codex, you can place the instructions in a root-level AGENTS.md file.
Provide your master resume and supporting experience documents privately.
Enable web access where available for job discovery and posting verification.
Submit a job description, job URL, or execution prompt.
Example prompts
Run instructions for this job description: [paste JD]
Run instructions for this job URL: [paste URL]
Run job search for quality assurance roles in Bengaluru.
Rerun ATS Simulator v2.7.0 after tailoring.
Application workflow
Extract mandatory and preferred requirements from the job description.
Compare requirements with verified candidate experience.
Identify gaps and request confirmation for unsupported keywords.
Obtain one-time permission to modify restricted resume sections.
Rewrite relevant experience bullets using the X-Y-Z formula: accomplished X, measured by Y, by doing Z.
Assess ATS compatibility before and after tailoring.
Draft a role-specific cover letter and perform final quality checks.
Job match scoring
Criterion
Weight
Mandatory skills
35%
Relevant experience
25%
Responsibilities
20%
Tools and domain knowledge
10%
Preferred qualifications
10%
Total
100%
Match score
Recommendation
90–100%
Strong match
80–89%
Recommended
70–79%
Conditional match
Below 70%
Low priority
ATS Simulator v2.7.0
Criterion
Points
Keyword alignment
30
Experience relevance
25
Core skills alignment
15
Responsibility alignment
15
Formatting and parseability
10
Qualifications
5
Total
100
Reports include estimated original and tailored scores, score improvement, matched and missing keywords, qualification gaps, and formatting risks. The target is 90+ only where truthfully achievable.
These scores are heuristic estimates, not results from an employer's ATS or guarantees of interview selection.
Live job search
The workflow aims to return only verified open postings published within the previous 24 hours and matching at least 80% of the candidate's verified profile. Each result includes the role, company, match score, posting time, work arrangement (remote, hybrid, or in-person), and direct application link. Unverified, expired, and duplicate listings are excluded from confirmed results.
Resume and cover letter standards
Use a single-column resume with Arial or Calibri, standard section headings, consistent bullets, reverse chronological experience, and verified achievements. Avoid complex tables, graphics, invisible keywords, and keyword stuffing.
Cover letters open with a relevant business problem or objective rather than a generic application statement. They connect verified experience to the role and stay within 275 words.
Suggested repository structure
ai-job-resume-architect/
├── README.md
├── AGENTS.md              # Optional Codex instructions
├── Job_Instructions.txt   # Master project instructions
└── .gitignore             # Exclude private resumes and outputs
Privacy and integrity
Keep personal resumes, contact details, and application outputs out of public repositories.
Preserve the original resume and obtain permission before editing restricted sections.
Never fabricate employment history, qualifications, skills, or performance metrics.
Disclose missing evidence and assumptions.
Review all generated materials before submitting applications.
Project status and limitations
This is an instruction-based AI workflow, not a standalone executable application or an independently validated ATS engine. Live job discovery requires web access and depends on publicly available posting information. No automatic application submission or background monitoring is included.
License
No license has been selected. The repository owner should choose a license before permitting reuse or redistribution.AI Job & Resume Architect
A prompt-driven ChatGPT/Codex workflow for evidence-based resume tailoring, job matching, ATS compatibility assessment, and personalized cover letters.
Overview
This project acts as an AI application architect and technical recruiter. It compares job requirements against a candidate's verified experience and produces targeted application materials without inventing skills, achievements, or metrics.
Features
Job description and keyword analysis
Four-row fit-gap analysis with weighted match scoring
Experience verification and application-specific editing permissions
ATS-friendly resume bullets using the X-Y-Z accomplishment formula
ATS Simulator v2.7.0 — an internal scoring rubric
Tailored cover letters limited to 275 words
Live job discovery targeting roles with at least 80% match, posted within the last 24 hours
Final factual accuracy and formatting checks
Getting started
Create a ChatGPT project or open a Codex workspace.
Add Job_Instructions.txt to the project instructions. For Codex, you can place the instructions in a root-level AGENTS.md file.
Provide your master resume and supporting experience documents privately.
Enable web access where available for job discovery and posting verification.
Submit a job description, job URL, or execution prompt.
Example prompts
Run instructions for this job description: [paste JD]
Run instructions for this job URL: [paste URL]
Run job search for quality assurance roles in Bengaluru.
Rerun ATS Simulator v2.7.0 after tailoring.
Application workflow
Extract mandatory and preferred requirements from the job description.
Compare requirements with verified candidate experience.
Identify gaps and request confirmation for unsupported keywords.
Obtain one-time permission to modify restricted resume sections.
Rewrite relevant experience bullets using the X-Y-Z formula: accomplished X, measured by Y, by doing Z.
Assess ATS compatibility before and after tailoring.
Draft a role-specific cover letter and perform final quality checks.
Job match scoring
Criterion
Weight
Mandatory skills
35%
Relevant experience
25%
Responsibilities
20%
Tools and domain knowledge
10%
Preferred qualifications
10%
Total
100%
Match score
Recommendation
90–100%
Strong match
80–89%
Recommended
70–79%
Conditional match
Below 70%
Low priority
ATS Simulator v2.7.0
Criterion
Points
Keyword alignment
30
Experience relevance
25
Core skills alignment
15
Responsibility alignment
15
Formatting and parseability
10
Qualifications
5
Total
100
Reports include estimated original and tailored scores, score improvement, matched and missing keywords, qualification gaps, and formatting risks. The target is 90+ only where truthfully achievable.
These scores are heuristic estimates, not results from an employer's ATS or guarantees of interview selection.
Live job search
The workflow aims to return only verified open postings published within the previous 24 hours and matching at least 80% of the candidate's verified profile. Each result includes the role, company, match score, posting time, work arrangement (remote, hybrid, or in-person), and direct application link. Unverified, expired, and duplicate listings are excluded from confirmed results.
Resume and cover letter standards
Use a single-column resume with Arial or Calibri, standard section headings, consistent bullets, reverse chronological experience, and verified achievements. Avoid complex tables, graphics, invisible keywords, and keyword stuffing.
Cover letters open with a relevant business problem or objective rather than a generic application statement. They connect verified experience to the role and stay within 275 words.
Suggested repository structure
ai-job-resume-architect/
├── README.md
├── AGENTS.md              # Optional Codex instructions
├── Job_Instructions.txt   # Master project instructions
└── .gitignore             # Exclude private resumes and outputs
Privacy and integrity
Keep personal resumes, contact details, and application outputs out of public repositories.
Preserve the original resume and obtain permission before editing restricted sections.
Never fabricate employment history, qualifications, skills, or performance metrics.
Disclose missing evidence and assumptions.
Review all generated materials before submitting applications.
Project status and limitations
This is an instruction-based AI workflow, not a standalone executable application or an independently validated ATS engine. Live job discovery requires web access and depends on publicly available posting information. No automatic application submission or background monitoring is included.
License
No license has been selected. The repository owner should choose a license before permitting reuse or redistribution.
