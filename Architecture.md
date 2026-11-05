# Architecture

```mermaid
flowchart LR
  React --> Express
  Express --> Auth[Account and ownership checks]
  Express --> Gemini[Image/audio/PDF extraction]
  Gemini --> Notes[Chunks and text embeddings]
  Express --> ADK[Google ADK]
  ADK --> Tools[Owner-scoped retrieval]
  Tools --> Notes
  Express --> Records[SQLite / Firestore]
  Express --> Files[Local media / optional GCS]
```

Passwords use scrypt; opaque HttpOnly session tokens are stored hashed. Server operations own credentials. Retrieval combines BM25 and cosine similarity; returned source IDs are checked before accepting citations/cards. File previews enforce the same ownership as session APIs.

The selected configuration uses Firestore and local media. Google Photos, GCS and Cloud Run are optional. No paid deployment or production-scale performance is claimed. [API contract](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Architecture-Contract.md).
