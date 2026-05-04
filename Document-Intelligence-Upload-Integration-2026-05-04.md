# Document Intelligence Upload Integration 2026-05-04

## Scope
Integrated Azure AI Document Intelligence into the homepage upload experience so users see an AI extraction summary before creating a review and uploading files.

No Azure resources were created or modified. Existing pre-provisioned services were reused.

## Implementation Summary

### App changes
- Added a server route to analyze an uploaded file via Azure Document Intelligence `prebuilt-read` model.
- Updated homepage upload UX to:
  - analyze first file,
  - show AI summary,
  - let user confirm with **Continue with review**,
  - then create review and upload documents.

### Files changed
- `app/api/analyze/route.ts`
- `app/components/HomeClientSection.tsx`
- `.gitignore` (ignore `.env.local`)
- `package.json` and `package-lock.json` (SDK dependency)

### Environment variables
- `AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT`
- `AZURE_DOCUMENT_INTELLIGENCE_KEY`
- Optional placeholders for future image-specific path:
  - `AZURE_COMPUTER_VISION_ENDPOINT`
  - `AZURE_COMPUTER_VISION_KEY`

## Validation

### Build validation
- Command: `npm run build`
- Result: success
- Notes:
  - one SDK typing mismatch was found during first build and corrected.
  - final build completed successfully.

### Runtime validation checklist
1. Open homepage while signed in.
2. Upload one supported document (for example PDF).
3. Confirm AI summary appears in upload zone.
4. Click **Continue with review**.
5. Confirm review is created and redirect to upload flow works.

## Rollback Plan

If rollback is needed:

1. Revert only this integration commit in the app repo:
   - `git revert <commit_sha>`
2. Remove environment keys from local deployment if required.
3. Redeploy app after revert.

If immediate local rollback is needed before push:

1. `git restore --source=HEAD -- app/components/HomeClientSection.tsx`
2. `git restore --source=HEAD -- app/api/analyze/route.ts`
3. `git restore --source=HEAD -- package.json package-lock.json .gitignore`

## Risks and follow-ups
- Very large scanned documents may return short/no text depending on scan quality.
- Optional future enhancement: route image-only uploads through dedicated Computer Vision endpoint for richer captions/labels.
