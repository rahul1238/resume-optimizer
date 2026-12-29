# 45-second live-app recording script

Status: no MP4 was recorded. The browser automation tool exposes screenshots but no video-recording API. The three supplied JPGs were captured from the real deployed app, using a real Gemini run with fictional sample data. No interface or model result was fabricated.

## Preparation

Open https://resume-optimizer-51.web.app/dashboard and sign in before recording. Use the supplied sample PDF (../pdf/alex-morgan-demo-resume.pdf) and sample-job-description.txt. A saved sample already exists under “Demo — Python & GenAI Engineer”. Do not record existing personal resumes. Record only the app content, excluding the navigation bar's account email, browser chrome, notifications, and other resume records. Keep a small “Fictional demo data” caption throughout.

Use your screen recorder for the actual browser interaction. Record at a readable desktop size; export H.264 MP4 at 1920×1080, 30 fps, with captions inside the safe area. These are suggested production settings, not a claim of tested platform limits. Prefer silent captions or a clear voiceover to background music. Use short cuts or 200 ms dissolves; keep interaction and output legible. Record the full model wait, then shorten it with an explicit “Generation wait shortened” caption. Do not imply a 45-second real processing time.

| Time | Actual action / shot | On-screen caption | Voiceover |
|---|---|---|---|
| 0–4 s | Open the live dashboard; frame only Upload Master Resume. | One master resume. A focused draft for each role. | “I built a resume optimizer around a reviewable workflow.” |
| 4–10 s | Enter the fictional demo title; select alex-morgan-demo-resume.pdf in the real picker. Cut past the picker. Show parsed filename. | Upload a PDF or DOCX master resume | “Start with a master resume containing the experience you can support.” |
| 10–17 s | Enter Backend Engineer — Python & GenAI, the fictional company, and the provided job description. | Add the target job description | “The job description gives the model a specific target.” |
| 17–24 s | Click Analyze match; show the completed analysis and Kubernetes gap. Shorten waiting explicitly. | Gemini compares the resume with the role | “Gemini identifies relevant experience and gaps, including skills the resume doesn’t support.” |
| 24–35 s | Click Generate improvements. Show Changes, then Questions. Show the Kubernetes clarification without inventing an answer. | Review the evidence. Clarify missing experience. | “I can inspect the proposed rewrite and supporting evidence, then confirm missing experience before adding it.” |
| 35–45 s | Show Preview and Edit, review the draft, and click Download PDF. End on the actual PDF preview with the repository link as a caption. | Review → edit → export PDF | “The final draft stays editable, with a PDF preview and export. The master resume remains separate.” |

## Review before publishing

The first sample run exposed a wrapped-line parsing issue: an extra “JSON.” project entry with a duplicated bullet. Review and remove this artifact through the existing editor before recording a final polished PDF export; do not describe the draft as flawless. The model’s match/confidence scores and the deterministic ATS-readiness/keyword-coverage values are advisory, not hiring probabilities or validated ATS results. Avoid presenting them as achieved performance metrics.

Caption for the recording: “From a master resume to a job-specific draft: Gemini analysis, evidence-backed edits, human review, and PDF export. Demonstrated in the live app using fictional sample data.”
