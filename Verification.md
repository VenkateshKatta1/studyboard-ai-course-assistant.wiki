# Verification

See the [current report](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Verification.md), [real-provider run](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/live-verification.json) and [retrieval comparison](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/evaluation-live.json).

Real image/audio extraction, ADK retrieval, cited answers, abstention, cards, saved reviews, fresh login and cross-account denial passed with Firestore and billing disabled. The sample narration is synthesized and labeled. Automated tests cover API/provider boundaries and bounded transient failures.

The small retrieval fixture is not a broad accuracy benchmark. The backend runs locally; the public site is a recorded walkthrough. Google Photos is optional and not claimed as live-verified.
