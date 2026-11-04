# "Google Database"

StudyBoard implements Firestore Native mode through the server-side Google Cloud SDK. It uses SQLite for local development through the same `get`, `set`, `list`, `delete` and transactional `mutate` interface. Actual cloud database evidence is **pending**. SQLite results and adapter tests do not demonstrate a deployed Google database.

Follow [Google Cloud Setup](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Google-Cloud-Setup.md) for the project, Firestore database, runtime service-account IAM, restrictive client rules, private media bucket and Cloud Run environment. Set `STORAGE_MODE=firestore`, `MEDIA_STORAGE_MODE=gcs`, `GOOGLE_CLOUD_PROJECT`, `FIRESTORE_DATABASE` and `GCS_BUCKET`. Cloud Run uses its attached service account; keep service-account keys and all provider secrets out of the repository.

The browser calls Express. The server SDK uses IAM and bypasses client Security Rules, so Express and service ownership checks enforce isolation. Client rules should deny direct web/mobile reads/writes. The runtime needs scoped Firestore and private bucket access as detailed in setup.

## Implemented collections

| Collection | Document key / main fields | Purpose |
|---|---|---|
| `users` | SHA-256 normalized email key; `id,name,email,passwordHash,createdAt` | Account and atomic email uniqueness |
| `authSessions` | Hashed opaque token; `ownerId,expiresAt` | HttpOnly application sessions |
| `studySessions` | UUID; `ownerId,title,subject,description,status,createdAt,updatedAt,processingJobId?` | User notebook/session |
| `assets` | UUID; `ownerId,sessionId,name,mimeType,kind,source,storageKey,status,text?,concepts?,warnings?,error?` | Imported/uploaded media and extraction state |
| `chunks` | Source ID; `ownerId,sessionId,assetId,title,text,page?,startSeconds?,endSeconds?,embedding?` | Searchable, citable evidence |
| `jobs` | UUID; `ownerId,sessionId,assetIds,status,total,processed,progress,leaseExpiresAt,error?` | Processing progress and interrupted-job recovery |
| `messages` | UUID; `ownerId,sessionId,role,text,citations?,insufficientEvidence?,createdAt` | Chat history/results |
| `flashcards` | UUID; `ownerId,sessionId,question,answer,sourceIds,dueAt,reviewCount,intervalDays?` | Grounded review cards and progress |
| `traces` | UUID; `ownerId,sessionId,provider,toolCalls,createdAt` | Actual retrieval/agent trace |
| `operations` | UUID; `ownerId,sessionId,operation,model,latencyMs,inputTokens?,outputTokens?,estimatedCostUsd?,createdAt` | Real model usage; unknown values remain null |
| `events` | UUID; `ownerId,eventType,sessionId?,latencyMs?,createdAt` | User activity and retrieval events |
| `oauthStates` | Server-generated state record; owner, verifier, expiry and use state | Single-use user-bound OAuth flow |
| `providerCredentials` | Owner ID; `ownerId,email,googleSubject,encryptedTokens,createdAt` | Photos authorization; never capture secret payloads |
| `photoPickers` | Picker ID; `ownerId,upstreamId,items?,pollIntervalSeconds,...` | Owner-bound Google selection lifecycle |

Original media lives at `users/OWNER_ID/assets/ASSET_ID` in the private GCS bucket. The Firestore asset stores the key, not public media bytes or a permanent Google Photos URL. Downloading uses `/api/assets/:assetId/file` after an ownership check.

## CRUD and queries used by the application

These are code examples from the adapter/service pattern, not executed cloud results. `ownerId` must come from the authenticated server session, and IDs must belong to that owner.

```js
// CREATE: studyService.createSession persists a server-generated record.
await store.set('studySessions', session.id, session);

// READ: filtered listing becomes a Firestore equality query.
await store.list('studySessions', { ownerId });
await store.list('chunks', { ownerId, sessionId });
// Equivalent SDK query:
db.collection('chunks')
  .where('ownerId', '==', ownerId)
  .where('sessionId', '==', sessionId);

// UPDATE: ownership is checked before this transactional mutation.
await store.mutate('studySessions', sessionId, current => ({
  ...current, title: 'Renamed study session', updatedAt: new Date().toISOString(),
}));

// DELETE: studyService.deleteSession checks ownership and cascades
// assets/media, chunks, messages, cards, jobs and traces before this removal.
await store.delete('studySessions', sessionId);
```

Firestore `list` paginates in batches of 500 using document cursors. `mutate` uses a Firestore transaction, protecting email uniqueness and session processing claims across instances. Operations/events remain separate audit/usage records when a study session is deleted; document any retained record policy before wider use.

## Actual database evidence to attach

| Operation | UI/API action | Firestore evidence |
|---|---|---|
| Create | Create a disposable session | TODO — real document and owner ID |
| Read | Reload list/detail and extracted notes | TODO — query/results and matching records |
| Update | Rename session; review a card | TODO — before/after title and review fields |
| Delete | Delete disposable session | TODO — removed session, related records and media |
| Isolation | Another member requests that resource | TODO — denied API result and separate owner data |

Capture each real member's results separately. Redact email addresses when appropriate and never expose password hashes, session hashes, OAuth token payloads, keys or unrelated personal records.
