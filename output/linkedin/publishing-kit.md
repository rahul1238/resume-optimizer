# LinkedIn publishing kit

A tailored resume still needs to tell the same true story.

Different job descriptions ask for different evidence. Manually choosing the right projects, rewriting bullets, and keeping every version consistent gets repetitive quickly.

I built an AI-powered Resume Optimizer to make that workflow easier to review.

Upload a PDF or DOCX master resume, add a job description, and Google Gemini analyzes the match and generates a tailored draft. You can inspect proposed changes, review supporting evidence, edit the result, and export a formatted PDF while keeping the master resume separate.

Under the hood: Python, FastAPI, Pydantic, Next.js, and TypeScript, with Firebase Authentication, Firestore, and Cloudflare R2. Gemini sits behind a provider interface, with structured responses and fallback models. PDF export uses LaTeX and Tectonic.

The most interesting engineering work was protecting context: keeping employment entries separate, checking rewritten bullets against source details, and surfacing unsupported skills for clarification.

My biggest learning: a useful LLM application needs validation, failure handling, and a clear review workflow around the model. Prompts alone don’t establish trust.

I’d love feedback from developers building GenAI systems and from recruiters or hiring managers reviewing resumes. Which change would make this workflow more useful to you?

GitHub: https://github.com/rahul1238/resume-optimizer

#GenAI #Python #BackendEngineering #BuildInPublic

## Two alternative hooks

1. The hardest part of my resume optimizer was deciding what the AI should leave unchanged.
2. I built a resume optimizer that makes every suggested change easier to question.

## Attachment caption

From a master resume to a job-specific draft: Gemini analysis, evidence-backed edits, human review, and PDF export. Captured in the live app using fictional sample data.

## Attachments

Three real application screenshots are available. Recommended publishing order: 03-review-and-pdf.jpg first (the strongest result), then 02-job-description.jpg, then 01-upload.jpg.

- 01-upload.jpg: Upload interface populated with a clearly labeled fictional resume title and tags.
- 02-job-description.jpg: Target role, fictional company, real job-description input and Analyze match action.
- 03-review-and-pdf.jpg: Original/suggested summary, supporting evidence, accept/reject controls and actual PDF preview.

Suggested alt text follows the descriptions above. The screenshots were cropped only to frame the workflow and exclude private account details. Values shown in the app are advisory scores for this sample, not measured hiring outcomes.

No MP4 was created: the connected browser tools do not expose recording. See recording-script.md for a complete 45-second shot list, narration, captions, privacy framing and export settings.

## Technical positioning

Emphasize practical GenAI integration: structured Gemini responses, model fallback, scoped evidence checks and human review. For backend roles, emphasize FastAPI service/repository boundaries, Firebase ownership checks, Firestore/R2 persistence, input validation and controlled PDF compilation. See technical-notes.md for source evidence and observed limitations.

No LinkedIn post was published. No application code was changed.
