# Phonetic Probe Assist - Claude Code project notes

## Project

Phonetic Probe Assist is a Next.js app for administering phonetic probes, recording IPA transcriptions and error patterns, tracking phoneme coverage and phonological processes, and exporting session data.

GitHub repo: Meepzilla/phonetic-probe-assist
Live site: https://phonetic-probe-assist.devinllewis-git.workers.dev
Hosting: Cloudflare Workers through the OpenNext Cloudflare adapter
Stack: Next.js 15.5.29, React 18.3.1, TypeScript, Tailwind, Radix UI, Recharts

## Commands

Install: npm install
Dev server: npm run dev
Typecheck: npm run typecheck
Build: npm run build
Cloudflare preview: npm run preview
Cloudflare deploy: npm run deploy

Use typecheck and build as the verification gates. Lint is not a reliable gate in this repo yet because ESLint is not configured as a completed setup.

## Current verification baseline

Typecheck baseline is 4 known errors. Do not treat these as new failures unless the count or signatures change:
- src/components/probe-administration.tsx: TS2345 errorType string versus ErrorType
- src/components/session-setup.tsx: TS7006 implicit any
- src/components/sh-ch-deep-probe-results.tsx: TS2307 missing @/lib/sh-ch-probe-constants module
- src/components/sh-ch-deep-probe-results.tsx: TS7006 implicit any

Build should exit 0. Next config currently ignores TypeScript and ESLint errors during builds, so a passing build does not replace the typecheck comparison.

## App structure

Main route: src/app/page.tsx
Client shell: src/components/phonetic-probe-client.tsx
Session setup: src/components/session-setup.tsx
Probe administration: src/components/probe-administration.tsx
Coverage and results: src/components/coverage-tracking.tsx and src/components/shared-coverage-details.tsx
Settings: src/components/app-settings.tsx
Scoring rules: src/lib/scoring.ts
Session persistence: src/lib/session-storage.ts
Word image library: src/lib/word-image-db.ts
Pictogram seeding: src/lib/pictogram-seed.ts
Phonological processes: src/lib/phonological-processes.ts
Student age helpers: src/lib/student-age.ts
PIP contrasts: src/lib/pip-contrasts.ts

## Data and storage rules

Session state persists in localStorage under a versioned key through src/lib/session-storage.ts. Word images live in IndexedDB through src/lib/word-image-db.ts and must not be folded into the localStorage session envelope.

Scoring must go through src/lib/scoring.ts. Do not reintroduce per-component percentage formulas. A production counts only under the shared scoring rule, and unadministered words must not silently count as correct unless the session scoring settings say so.

If a flagged behavior could be intentional design rather than a defect, keep the behavior available behind a toggle or setting instead of removing it outright.

## Pictograms

The app bundles 599 ARASAAC pictograms as defaults. The manifest is public/pictograms/manifest.json. On first launch, src/lib/pictogram-seed.ts fetches the manifest, compares it with the IndexedDB word image library, downloads only missing pictograms, writes them through the existing word image wrapper, and sets a completion flag only when the full set is present.

Important asset note: in the canonical Muse workspace tree, the PNG files live under public/pictograms/ and deploy from there. The GitHub repo carries the manifest and code, but the PNG binaries were not pushed through the Muse snapshot route because that route is text-only. A fresh GitHub clone may need the PNG files restored under public/pictograms/ before a deploy can serve the bundled defaults.

ARASAAC pictograms are CC BY-NC-SA. Keep the attribution in Settings intact.

## Deployment notes

GitHub pushes do not auto-deploy. Deploy from a local tree that matches the intended repo state and contains the public/pictograms PNG files. In the Muse workspace, the deploy helper is ~/workspace/custom-connectors/custom.cloudflare/bin/cf-deploy.py. In a normal local Claude Code setup, use npm run deploy after Wrangler is authenticated.

After a deploy that touches pictograms, verify more than the home page: check /pictograms/manifest.json and at least one image URL, including en:desk.png. The desk pictogram should be ARASAAC 26071, the writing desk image, not the old keys image.

## Working agreements

Make targeted edits and preserve untouched sections. Before changing scoring, persistence, exports, or image storage, read the shared modules listed above and keep behavior consistent across results screens and exports. Do not add secrets to the repo. Do not restore the removed Firebase or Genkit AI features unless Devin explicitly asks for that direction.
