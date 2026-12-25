# SevaPilot

**SevaPilot** is a scholarship application pre-submission verification copilot. It helps applicants check eligibility, document completeness, validity, and cross-document consistency before submitting their application.

## Architecture & How It Works

SevaPilot separates **AI-powered document extraction** from **deterministic verification**:

1. **Gemini Document Extraction (`/api/analyze-document`)**
   - A Vercel serverless function (`api/analyze-document.ts`) accepts uploaded documents (PDF or images), computes a SHA-256 hash for temporary in-memory caching, and uses the Google Gemini API (`@google/genai`) to extract structured metadata (document type, owner name, issue/expiry dates, income amount, CGPA, and confidence/notes).
2. **Deterministic Verification Engine (`src/verificationEngine.ts`)**
   - Runs rule-based TypeScript checks against the applicant's form data and extracted document metadata.
   - Evaluates eligibility (CGPA and annual income thresholds), required fields and format validation (phone, Aadhaar, IFSC), document completeness, document type matching, expiry/near-expiry dates, cross-document consistency (name, income, and CGPA matching), and duplicate uploads.
3. **Contextual Assistant (`src/components/AIChat.tsx`)**
   - A deterministic, rule-based assistant (`Ask SevaPilot`) that reads the generated `VerificationReport` to explain why an application is or isn't ready, what to fix first, and which documents or eligibility criteria were flagged. It does not call an external LLM.

## Key Features

- **Verification Dashboard (`src/components/Dashboard.tsx`)**: Displays an overall readiness score, pass/fail/warning counts, prioritized action plan, and per-check explanations. Users can re-upload documents and re-run the verification check directly from the dashboard.
- **Evidence Map**: Links form fields and eligibility rules to the corresponding uploaded documents and extracted values so applicants can see exactly where mismatches or missing evidence occur.
- **Demo Scenarios (`src/data.ts`)**: Includes four built-in test scenarios—**Ready Application**, **Missing Document**, **Wrong / Expired Docs**, and **Inconsistent Info**—to demonstrate how the verification engine handles different cases without uploading real files.

## API Endpoints

- `POST /api/analyze-document` (`api/analyze-document.ts`): Extracts structured metadata from an uploaded document using the Gemini API. Uses an in-memory `Map` keyed by SHA-256 file hash to cache extraction results during the serverless instance lifetime.

## Tech Stack

- **Frontend**: React 19, TypeScript, Vite
- **Serverless API**: Vercel Node.js Functions (`@vercel/node`)
- **AI Extraction**: Google Gemini API (`@google/genai`)
- **Linting**: `oxlint`

## Installation & Local Development

### Prerequisites

- Node.js and npm
- [Vercel CLI](https://vercel.com/docs/cli) (required to run the `/api/analyze-document` serverless function locally)
- A Google Gemini API key (`GEMINI_API_KEY`)

### Setup

1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file in the project root with your Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
3. Run the app with Vercel CLI so both the Vite frontend and `/api/analyze-document` serverless function are available locally:
   ```bash
   vercel dev
   ```
   *(Running `npm run dev` starts only the Vite frontend; document extraction via `/api/analyze-document` requires `vercel dev` or a deployed Vercel environment.)*

4. Lint and build:
   ```bash
   npm run lint
   npm run build
   ```

## Limitations & Privacy Notice

- **Prototype Only**: SevaPilot is a prototype pre-submission verification copilot, not an official institutional or government verification authority.
- **No Authentication**: There is no user login or account system.
- **No Database Persistence**: Applicant data and verification reports are not persisted to a database.
- **Temporary In-Memory Caching**: Document hash caching in `api/analyze-document.ts` is stored in memory only and resets when the serverless instance restarts.
- **No Direct Submission**: SevaPilot does not submit applications to any scholarship portal.
- **AI Extraction Accuracy**: Gemini-based document extraction may occasionally misread or miss fields depending on document quality and formatting.
- **Sensitive Data Warning**: Uploaded documents are sent to the Google Gemini API for processing. Avoid uploading sensitive real personal documents until appropriate privacy and security safeguards are implemented.
