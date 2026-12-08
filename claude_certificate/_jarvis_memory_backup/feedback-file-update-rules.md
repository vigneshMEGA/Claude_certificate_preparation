---
name: feedback-file-update-rules
description: "After every lesson/exercise/test/review in cert training, automatically update the 8 tracking .md files and report each change"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 2a55e15a-0194-443b-8f9b-60e012d18bcd
  modified: 2026-12-07T19:03:02.205Z
---

In certification training (see [[cert-training-progress]]), the user requires that at the end of every lesson, exercise, test, assessment or review session I update the tracking files in the workspace root without being asked: STUDY_PLAN.md, PROGRESS_TRACKER.md, WEAK_AREAS.md, CERTIFICATION_READINESS.md, RESULTS.md, LESSONS.md, EXERCISES.md, MOCK_TESTS.md (all created on 2026-12-08).

On 2026-12-08 the user also asked for per-domain copies: folders Domain_1_... to Domain_8_... each hold the same 8 files scoped to that domain. Update the domain folder's files AND the root files (the root files are the overall summary).

For each file that changed, report: (1) the modified section, (2) the full updated content, (3) why it was updated.

**Why:** the user explicitly set this as a standing rule ("Never wait for the user to ask for updates").
**How to apply:** finish each session by editing the files that are affected, then report them in the 3-part format. Keep mock-test answer keys out of MOCK_TESTS.md until the test is graded; they live in memory.
