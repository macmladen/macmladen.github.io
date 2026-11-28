---
id: TASK-98
title: 'MM-98: Questions stream answers 204 while questions are closed'
status: Done
assignee: []
created_date: '2026-11-28T14:17:58Z'
updated_date: '2026-11-28T14:22:08Z'
labels:
  - fix
milestone: m-5
dependencies: []
ordinal: 1000
---

## Description

<!-- SECTION:DESCRIPTION:BEGIN -->
Effort: S. Estimate: 0.5. Actual: . Billable: no. AI cost: pending script. AI time: 6 min. Incident 2026-11-27/28: Cloudflare mailed that the Workers free-tier CPU limit (10 ms per invocation) was exceeded 100+ times in 24 h. Cause (Fable, from the Workers and zone analytics APIs): /api/questions/stream/ polls D1 every two seconds for up to 30 minutes per connection for every visitor of the talk page, regardless of the questions_open switch, which has been closed since September. Each connection exhausts the CPU budget in about 30 s, is killed with exceededResources, and the browser EventSource reconnects; ~1,600 such kills in 24 h from what looks like one open tab. Mladen's decision 2026-11-28: no paid plan; when questions are not open, refuse the call immediately. Spec: the stream endpoint reads the host cookie and the state once, as now; when questionsOpen is false and the caller is not the host it responds 204 No Content with Cache-Control no-store and no body, never starting the stream or the polling loop. A 204 is the one status that makes a browser EventSource stop reconnecting for good. The host keeps the full stream while closed, so the switch on the talk page still appears. Nothing else changes: no new client logic, no shorter lifetime, the endpoint and the feature stay for the next talk.
<!-- SECTION:DESCRIPTION:END -->

## Acceptance Criteria
<!-- AC:BEGIN -->
- [x] #1 With questions_open = 0 and no host cookie, GET /api/questions/stream/ returns 204 within one second, with Cache-Control: no-store and an empty body, and D1 is queried only for the state (no questions query, no polling)
- [x] #2 With questions_open = 0 and a valid host cookie, the stream behaves exactly as before (state and questions events, polling)
- [x] #3 With questions_open = 1, host or not, the stream behaves exactly as before
- [x] #4 The file comment at the top of stream.ts explains the 204 and why (EventSource stops on 204); the README 'Live questions' section mentions the closed-state behaviour in one sentence
- [x] #5 npm run build and npm test pass; no other file changed
- [x] #6 Task administration done: Actual, AI cost, AI time, Final Summary, status Done, closing commit contains the task file
<!-- AC:END -->

## Final Summary

<!-- SECTION:FINAL_SUMMARY:BEGIN -->
Done 2026-11-28 by coder (Opus 5.5). src/pages/api/questions/stream.ts reads the state once when the request arrives; while questions_open is closed and the caller is not the host it answers 204 No Content with Cache-Control no-store and no body, before any stream, questions query or polling. The host while closed, and everyone while open, get the stream exactly as before; it starts from that same reading, so the D1 query sequence per connection is unchanged (state, version, list, then state + version every 2 s). A state read that throws now answers 503 with the same text as the missing-binding branch, mirroring POST /api/questions/; before, it opened a 200 stream that closed at once. The file comment and the README endpoint row for GET /api/questions/stream/ explain the 204 and the reload it costs. npm run build passes; npm test passes (285 checks, 0 failed). No test added to scripts/test-questions.mjs: the endpoint imports cloudflare:workers, which that file deliberately does not fake. Instead the endpoint was driven once in a throwaway Node harness with a stubbed cloudflare:workers and a recording fake D1 (scratchpad, not committed): 18/18, covering all four open/host combinations, the 204 in about 8 ms with one state query and none 2.5 s later, and the 503. Open point for Mladen: a guest page loaded while the questions are closed does not see them open without a reload, so the run-book line that the band appears on every open page within two seconds no longer holds for pages opened before the switch. Not deployed. Raw figures: AI time 6 min, about 29 tool calls, one subagent session, no further subagents.
<!-- SECTION:FINAL_SUMMARY:END -->
