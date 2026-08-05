# Bisaya-Tagalog Transcription + Study Notes

**Status:** ✅ Working MVP (tested end-to-end successfully)

## Link to resources
Demo Video: https://drive.google.com/file/d/1wO61PnIY0KjxNN2AOgMyuZCB12-QGhgl/view?usp=sharing
Sample Video: https://drive.google.com/file/d/10q1JVEHyM7AYs43D8MIJKGJw5sgaKH6B/view?usp=sharing
Transcribed Output: https://docs.google.com/document/d/1CsIGXlrs3MaJUPHtg_sUPkJNT7xzpObntxCIc4yicF8/edit?usp=sharing
Another Sample: https://drive.google.com/drive/folders/1gDn02vaJJ1Os9iWs6cw9rkr6cbzGaY6d?usp=sharing

## What it does

A student submits a Google Drive link to a lecture/video recording via a form. The workflow:

1. Downloads the video from Google Drive
2. Transcribes it (handles English/Tagalog/Bisaya code-switching)
3. Sends the transcript to Claude for a summary, keyword glossary, and line-by-line study notes
4. Creates a Google Doc with everything formatted for studying

## Architecture

```
Submit Video Link (Form)
  → Extract Drive File ID
  → Download Video from Drive
  → AAI Upload (AssemblyAI)
  → AAI Request Transcript
  → AAI Wait (8s) ⟲ AAI Check Status ⟲ AAI Is Done? (loops until complete)
  → Summarize + Extract Keywords (Claude via OpenRouter)
  → Parse Claude JSON
  → Build Final Document Text
  → Create Google Doc
  → Insert Notes into Doc
```

## Services used

| Service | Purpose | Why |
|---|---|---|
| Google Drive | Source video storage | Where friends already keep recordings |
| AssemblyAI | Transcription (Universal-2 model) | Handles Tagalog natively with code-switching detection; no restrictive file-size cap like Whisper (25MB) |
| OpenRouter | Runs Claude Sonnet 5 for summarization | Already had funded credits; avoided separate Anthropic billing/verification |
| Google Docs | Final output | Easy for friends to open and study from |

## Credentials required (all Header Auth type in n8n)

- **AssemblyAI** — header `authorization`, value = AssemblyAI API key
- **OpenRouter Header Auth** — header `Authorization`, value = `Bearer <OpenRouter key>`
- Google Drive OAuth2 (personal account)
- Google Docs OAuth2 (personal account)

## Known limitations

- **Bisaya/Cebuano isn't natively supported** by any major transcription provider (Whisper or AssemblyAI). We use the Tagalog (`tl`) language code as the closest relative — works reasonably well but isn't perfect, especially for Bisaya-only segments.
- **Whisper-family APIs (OpenAI, OpenRouter) cap file uploads at 25MB** — this is why we use AssemblyAI instead, which handles larger files without that ceiling.
- **Publish lag:** after editing a node in this n8n instance, changes sometimes don't take effect on the live/active version until you explicitly deactivate and reactivate the workflow.
- No error handling branch yet (e.g., what happens if AssemblyAI returns a failed transcription status) — worth adding before wider use.

## Possible next steps

1. Test with a longer, more realistic lecture recording (current test was only ~12-28 seconds)
2. Add error handling for failed transcriptions or bad Drive links
3. Start collecting corrected transcripts from friends as training data for a future fine-tuned Bisaya model
4. Build the subscription/access-tier layer once the core tool is validated with real users
