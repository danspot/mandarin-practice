# Mandarin Practice

A standalone Traditional Chinese practice app with four sections:

| Section | Items | Feedback |
| --- | --- | --- |
| Reading | 10 questions | Section score and answer explanations |
| Writing | 2 prompts, up to 2,500 characters each | Unscored |
| Listening | 5 questions | Section score, explanations, and transcripts |
| Speaking | 2 prompts | Unscored recording and playback |

The content is original practice material, rebuilt around a sample test recording's sequence: short signs and cards, advertisements, longer passages, number and time listening, student dialogues, an opinion interview, and personal writing and speaking. It is not an official proficiency assessment.

## Use

Open the GitHub Pages URL in Edge or another modern browser. Use **Voice settings** to select a main Mandarin voice and a second speaker for dialogues. Natural Taiwan Mandarin voices are preferred automatically. Online voices require an internet connection; installed voices work offline.

Listening questions 1–4 use the selected voices. Question 5 plays an embedded two-voice Mandarin radio interview with a faster broadcast mix. The speed control also works on the recording.

If no Mandarin voice is available, add Chinese (Taiwan) under Windows **Settings > Time & language > Speech > Manage voices > Add voices**, then restart the browser.

Allow microphone access to record speaking responses. You can also practice aloud without recording. There are no time limits.

Answers and progress are saved in this browser's local storage. Recordings are stored in its IndexedDB when available. Use the download buttons to keep copies. No answers or microphone recordings are uploaded by the app. Browser-provided online speech voices may send the listening passage to their voice service for synthesis.

## Hosting

This repository has no build step or external JavaScript dependencies. `index.html` contains the app, styles, and practice material. `.nojekyll` tells GitHub Pages to serve the static files directly.

In repository **Settings > Pages**, use **Deploy from a branch**, select the repository's default branch and **/(root)**, and save.

GitHub Pages serves the app over HTTPS, which supports browser microphone permissions. Saved progress is specific to the browser and site address; progress from a local file does not transfer automatically.
