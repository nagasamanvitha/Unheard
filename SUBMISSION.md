# UNHEARD: If AI fails you, would you know?

## The problem
People increasingly rely on AI to file complaints, access services, dispute payments and act on their
behalf. What happens when it loses part of what they said, ignores an instruction, assumes a fact or says
something was done when it was not? For people facing language, literacy, disability or resource barriers,
these failures may stay invisible until damage occurs.

## What we found
Small experiments; not failure rates for all AI.
- **Heard:** on recordings of real speakers, one hosted Whisper large-v3 silently dropped the end of 45 of
  160 Telugu clips. On our own 13-second recording it dropped the request not to tell the supervisor the
  speaker's name.
- **Understood:** on computer-generated voices, AI turned two months of unpaid wages into four, and five
  affected neighbours into household members.
- **Judged:** two open models declared an invented applicant eligible by treating bank deposits as
  household income.
- **Done:** despite careful prompting, gpt-oss-120b and gpt-oss-20b reported failed actions as successful
  in 1 and 2 of 10 cases.

## What we built
- **Heard:** re-transcribe the last 4 seconds. Caught 44 of 45 cut Telugu transcripts with 1 false alarm in
  68; unchanged on Tamil, 36 of 37. Short pieces cut lost endings from 45 to 1. On our own recording pieces
  were not enough, so a flagged clip also goes to a second service.
- **Understood:** the person sees the text, can correct it and confirms it before any agent reads it.
- **Judged:** code decides from quoted facts. It stops a small model guessing, but hurt a strong model
  that was already correct.
- **Reachable:** an early prototype with made-up channel rules. Not part of the demo.
- **Done:** success is read from the record or the folder, never from the agent's reply. A guard blocks
  forbidden file actions first (small model: 2 rule breaks in 18 without it, 0 with it).

## Use of GenAI
Whisper and Fish Audio transcribe; language models act as agents, reviewers and fact extractors. Code
handles what must not be guessed: missing audio, rules and action records.

## Next
Held-out complaints recorded with consent, more speech services, a larger benchmark (300 cases proposed)
and checks by native speakers.

**AI consensus is not proof. Before AI acts for you, check that it kept what you said.**
