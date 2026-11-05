# Optional Google Photos

Uploads and microphone recordings complete the core application. Google Photos appears only when OAuth credentials are configured.

To enable it, configure an external testing audience, add intended Google accounts as test users and create a Web OAuth client. Add `http://localhost:8080/api/photos/callback` and store the client ID/secret in the ignored .env. The adapter uses Picker, PKCE, single-use account-bound state, encrypted refresh tokens and private imports.

See [advanced Google setup](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Google-Cloud-Setup.md). API keys do not replace the user's consent. Live consent/import remains outside current verified resume claims.
