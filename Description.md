# Description

StudyBoard preserves the supplied Project 1 React components, cream/mint/teal styles, photographs and Home/About/Contact pages. A signed-in user creates a study session, adds personal material, processes it, searches its evidence and reviews source-linked cards. Google Photos Picker uses each user's own OAuth consent. The browser records fresh audio instead of relying on fixed samples.

```mermaid
flowchart TD
  UI[React UI and microphone] --> API[Express API / Node 24+]
  Picker[Google Photos Picker] -->|authorized selected bytes| API
  API --> AI[Gemini image/audio/PDF extraction]
  AI --> Index[Source chunks and embeddings]
  API --> Agent[Google ADK agent]
  Agent --> Search[search_notes and list_notes]
  Search --> Index
  API --> Store[SQLite locally / Firestore in cloud]
  API --> Media[Local files / private GCS]
  API --> Metrics[Events, traces and model usage]
```

The API binds ownership to its HttpOnly session. ADK retrieval tools capture the current user/session, rather than accepting model-provided owner IDs. Returned citations are checked against retrieved chunks. Local mode answers with real excerpts; Google mode uses actual configured providers. A citation ID proves a source relationship, not full semantic correctness.

## Major code files and functions

| File | Major functions / responsibility |
|---|---|
| [backend/src/server.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/server.js) | Start HTTP listener; `shutdown` drains work and closes resources |
| [backend/src/app.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/app.js) | `createApplication`: middleware, validation, authentication, API routes and production frontend serving |
| [backend/src/config.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/config.js) | `getConfig`: environment settings, limits and provider readiness |
| [backend/src/lib/crypto.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/lib/crypto.js) | `digest`, `randomToken`, `hashPassword`, `verifyPassword`, `encryptJson`, `decryptJson` |
| [backend/src/lib/errors.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/lib/errors.js) | `AppError`, `errorHandler`: consistent safe JSON errors |
| [backend/src/repositories/documentStore.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/repositories/documentStore.js) | `createSqliteStore`, `createFirestoreStore`, `createDocumentStore`; `get/set/list/delete/mutate` |
| [backend/src/repositories/mediaStore.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/repositories/mediaStore.js) | `createMediaStore`: private local/GCS save, read and delete |
| [backend/src/services/authService.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/services/authService.js) | `createAuthService`, `publicUser`; register/login/logout and hashed-token session lookup |
| [backend/src/services/photosService.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/services/photosService.js) | `createPhotosService`, `isTrustedPhotosUrl`, `normalizeDurationSeconds`; OAuth, refresh, Picker lifecycle and bounded media download |
| [backend/src/routes/photosRoutes.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/routes/photosRoutes.js) | `createPhotosRouter`, `credential`, `importSelected`; user-bound state, Picker selection and import |
| [backend/src/services/aiService.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/services/aiService.js) | `createAiService`, `normalizeUsage`; `extractMedia`, `embedTexts`, `runStudyAgent`, actual SDK tools, bounded calls and usage capture |
| [backend/src/services/retrievalService.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/services/retrievalService.js) | `tokenize`, `makeChunks`, `cosineSimilarity`, `retrieveChunks`, `localAnswer`, `parseCitations` |
| [backend/src/services/studyService.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/services/studyService.js) | `createStudyService`; ownership, session CRUD, `addFile/addNotes`, `process/indexAsset/executeJob`, recovery, `chat`, cards/reviews and `analytics` |
| [frontend/src/app/main.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/app/main.jsx) | React workspace entry point |
| [frontend/src/app/App.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/app/App.jsx) | `App`, `loadSessions`, `logout`, `deleteSession`, `savedSession`, `openCitation`; workspace orchestration |
| [frontend/src/login/main.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/login/main.jsx) | `LoginApp`, `LoginForm`, `CreateAccountForm`, `nextLocation`; account flow and safe redirect |
| [frontend/src/SiteNav.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/SiteNav.jsx) | `SiteNav`: shared navigation, account and analytics actions |
| [frontend/src/components/SessionCard.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components/SessionCard.jsx) | `SessionCard`: selectable session summary |
| [frontend/src/components/SessionEditor.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components/SessionEditor.jsx) | `SessionEditor`, `save`: create/update dialog |
| [frontend/src/components/UploadStudio.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components/UploadStudio.jsx) | `UploadStudio`, `RecordingPanel`, `addFiles`, `uploadFiles`, `saveNotes`; upload, typed notes and fresh recordings |
| [frontend/src/components/PhotosPanel.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components/PhotosPanel.jsx) | `PhotosPanel`, `connect`, `disconnect`, `openPicker`, `poll`, `importSelected` |
| [frontend/src/components/BoardPreview.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components/BoardPreview.jsx) | `BoardPreview`, `SourceViewer`, `ProcessingStatus`; source display, processing, deletion and excerpts |
| [frontend/src/components/TutorPanel.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components/TutorPanel.jsx) | `TutorPanel`, `submit`, `readableCitationText`; questions, answers and source actions |
| [frontend/src/components/FlashcardDeck.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components/FlashcardDeck.jsx) | `FlashcardDeck`, `generate`, `review`; source cards and persisted review scheduling |
| [frontend/src/components/AnalyticsPanel.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components/AnalyticsPanel.jsx) | `AnalyticsPanel`: real user activity, model operations and JSON export |
| [frontend/src/components/Common.jsx](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components/Common.jsx) | `Modal`, `Spinner`, `ErrorNotice`, `EmptyState`, `StatusBadge`, `handleTabNavigation` |
| [frontend/src/hooks/useRecorder.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/hooks/useRecorder.js) | `useRecorder`, `start`, `releaseMicrophone`; media permission/lifecycle, blob and preview |
| [frontend/src/hooks/useSessionData.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/hooks/useSessionData.js) | `useSessionData`, `load`; selected session data, refresh and active-job polling |
| [frontend/src/services/api.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/services/api.js) | `request`, `ApiError`, `api`, `assetUrl`, formatting; authenticated same-origin API client |
| [frontend/js/site.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/js/site.js), [frontend/css/site.css](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/css/site.css) | Retained static-page behavior and shared responsive styling |
| [frontend/vite.config.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/vite.config.js) | Static/app/login build entries and development API proxy |
| [scripts/dev.mjs](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/dev.mjs), [doctor.mjs](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/doctor.mjs) | Development process startup and secret-safe configuration diagnostics |
| [scripts/evaluate.mjs](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/evaluate.mjs) | Labeled retrieval/abstention evaluation and optional real-embedding comparison |
| [scripts/generate-issues.mjs](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/generate-issues.mjs) | Code-file issue manifest generation |
| [scripts/publish-wiki.mjs](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/publish-wiki.mjs) | `rewriteLinks`, `git`; review/publish exact wiki titles through a bare Git repository while preserving Home |
| [scripts/generate-deliverables.py](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/generate-deliverables.py), [render-pdf-previews.ps1](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/render-pdf-previews.ps1) | Draft proposal/slides/analytics PDF generation and native Windows page rendering |
| [scripts/deploy-cloud-run.ps1](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/deploy-cloud-run.ps1) | Review-only default plan; explicit provisioning, remote build and Cloud Run deployment |
| [backend/test/application.test.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/test/application.test.js), [providers.test.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/test/providers.test.js), [firestore.test.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/test/firestore.test.js) | API/tenant behavior, SDK/provider boundaries and Firestore adapter behavior |

## Commits, issues and five board snapshots

Use the repository's real [commit history](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/commits/) and [issues](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/issues). The implementation is pushed; the [verified baseline commit](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/commit/2f0107bf81c70b3ea954ea1461d5b5c7771c44ea) passed hosted checks. All 52 component files have unique [published issue mappings](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/issue-tracking.json), matched against the [manifest](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/github-issues.json). Tracking began after implementation; earlier board history is not claimed. TODO: add the actual project-board URL and capture its real progress over time.

| Genuine snapshot | Capture timestamp | Board / issue context | Screenshot |
|---|---|---|---|
| 1 | TODO | TODO | TODO — actual first captured state |
| 2 | TODO | TODO | TODO — later captured state |
| 3 | TODO | TODO | TODO — later captured state |
| 4 | TODO | TODO | TODO — later captured state |
| 5 | TODO | TODO | TODO — later captured state |

Keep the five screenshots as real development history. Do not manufacture historical timestamps or earlier board states. Follow [Demo Evidence Checklist](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Demo-Evidence-Checklist.md).
