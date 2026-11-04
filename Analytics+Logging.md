# Analytics+Logging

The outline assigns 50 points to a separate analytics/logging rubric. That linked rubric was not included in the supplied PDF and has not been verified. Obtain it and map every criterion before finalizing this report. A [DRAFT analytics/logging report PDF](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/deliverables/Analytics-Logging-Report.pdf) is available. The final measured comparison remains **TODO**; no live Google measurement is claimed.

StudyBoard stores owner-scoped activity `events`, model `operations` and agent `traces`. Events include source/session changes, processing, retrieval and answered questions. Model records include operation, provider, model, status, elapsed time and actual available usage metadata. Token/cost fields remain unknown when metadata or pricing is unavailable; estimated cost is not an invoice. `/api/analytics` and `/api/analytics/export` expose the signed-in user's records.

## Current measured local baseline

Source: [evaluation-results.json](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/evaluation-results.json), generated `2026-11-04T20:39:36.637Z`, dataset version `1.0`, twelve labeled questions. This small fixture evaluates retrieval/abstention behavior rather than all generated-answer correctness. Values below describe this recorded run and can change when rerun.

| Metric | Recorded local BM25 result | Real Gemini embedding comparison |
|---|---|---|
| Hit rate at 3 on supported questions | 1.0 | Not run |
| Mean reciprocal rank on supported questions | 1.0 | Not run |
| Abstention accuracy on the 2 unsupported questions | 1.0 | Not run |
| Citation ID validity | true | Not run |
| Average retrieval latency, all 12 queries | 0.201 ms | Not run |
| Provider operations | None in this run | Not run |

These fast in-process retrieval timings omit HTTP, media extraction and full model response time. Do not use them as an end-to-end Google latency claim. Valid source IDs do not prove that an answer's wording is semantically correct.

## Reproducible comparison

```powershell
# Local lexical baseline, no provider request
npm run evaluate

# Actual Gemini embeddings; configure the real server key first
npm run evaluate -- --live
```

Use the same labeled dataset/questions, record date/model/environment and retain both result sets. Report hit rate, reciprocal rank, abstention, citation validity, latency distribution, actual available token counts and estimated cost with pricing date. Include failed requests and unknown fields. Do not fill the unrun comparison with invented values.

For application-level logging, perform the same photo, fresh audio, question and card workflow on the deployed revision for each real member. Correlate application operation IDs/timestamps with sanitized Cloud Run request/error logs and the corresponding persisted records. Compare what each logging source reveals, identify missing context and demonstrate how a real failed or rejected operation is diagnosed. Keep raw media text, email addresses, OAuth tokens and keys out of shared logs.

## Report and evidence to complete

| Required item | Actual evidence |
|---|---|
| Separate rubric received and criterion mapping | TODO |
| Baseline and real-embedding runs with environment/date | Baseline JSON linked above; live run TODO |
| Real deployed photo/audio/agent operation usage and latency | TODO |
| Sanitized Cloud Run logs and application-event comparison | TODO |
| Two members' per-user exports and observed differences | TODO |
| Actual analysis, limitations and conclusions from those measurements | TODO |
| Final analytics/logging report PDF | [DRAFT PDF available](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/deliverables/Analytics-Logging-Report.pdf); TODO — finalize after real measurements and rubric review |

See [Google Cloud Setup](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Google-Cloud-Setup.md) for log retrieval and [Demo Evidence Checklist](https://github.com/VenkateshKatta1/studyboard-ai-course-assistant/blob/main/documentation/Demo-Evidence-Checklist.md) for capture details.
