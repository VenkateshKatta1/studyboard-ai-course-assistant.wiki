# Code

Complete source repository: [VenkateshKatta1/studyboard-ai-course-assistant](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant). TODO: record the final pushed commit after final checks. The repository was created publicly; creation alone does not establish that the final code has been pushed.

| Area | Source and contents |
|---|---|
| Frontend HTML | [Home](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/index.html), [About](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/about.html), [Contact](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/contact.html), [workspace entry](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/app/index.html), [login entry](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/login/index.html) |
| Frontend React | [App](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/app/App.jsx), [components](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/components), [hooks](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/hooks), [navigation](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/SiteNav.jsx), [API client](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/services/api.js), [login](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/src/login/main.jsx) |
| Frontend styling and static behavior | [site.css](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/css/site.css), [site.js](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/js/site.js), [Bootstrap assets](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/public/vendor) |
| Retained Project 1 images | [images](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/public/images): `home-hero.jpg`, `about.jpg`, `contact.jpg`, `app-board.jpg`, `signin.jpg` |
| Backend entry/config/routes | [server](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/server.js), [application](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/app.js), [config](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/config.js), [Photos routes](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/routes/photosRoutes.js) |
| Backend business/provider logic | [services](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/services): auth, study, retrieval, Gemini/ADK and Google Photos |
| Backend data/media/security | [repositories](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/repositories), [crypto/errors](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/src/lib) |
| Verification | [backend tests](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/backend/test), [evaluation script](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/evaluate.mjs), [evaluation results](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/evaluation-results.json) |
| Build/deploy | [root package](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/package.json), [Dockerfile](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/Dockerfile), [Cloud Build](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/cloudbuild.yaml), [Cloud Run script](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/scripts/deploy-cloud-run.ps1), [Vite config](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/frontend/vite.config.js) |
| Setup and assignment mapping | [README](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/README.md), [Google Cloud Setup](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Google-Cloud-Setup.md), [requirements](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Project2-Requirements.md), [proposal](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Proposal.md) |

The [Description](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/wiki/Description#major-code-files-and-functions) lists major functions for each code file. `DockerContainer` preserves the original Project 1 Apache configuration; Project 2 production uses the root Express container. Generated personal data, secrets, local databases, uploads and dependency directories are intentionally excluded from source control.

From the repository root on Node 24+:

```powershell
npm ci
npm test
npm run build
npm start
```

Open `http://localhost:8080`. For development use `npm run dev`. For configuration diagnostics use `npm run doctor`. For the labeled lexical evaluation use `npm run evaluate`; a credentialed comparison requires `npm run evaluate -- --live` and makes actual Gemini requests. Follow the setup guide before cloud deployment.
