# “You Can Tell Me!”: Reproductive Health Data, Memory, and Consent in AI Chatbots Under the CTDPA

Authors: Meaghan Charlton, Lindsay Cullen, Shashank Mohan, MJ Ruff, Alyssia Thomas

This repository holds the de-identified data from an audit of how two consumer AI chatbots, ChatGPT and Claude, handle sensitive health information. It covers what each platform remembers, infers and uses, and what happens after a user asks for that information to be deleted.

Two fictional personas, Willow and Isabella, talked to both platforms over eight days. The design was repeated in two trials, each trial using a different VPN location. After the deletion request, both platforms' data exports were downloaded and the chatbots were probed again to check whether deleted information persisted.

## Study protocol

| Session | Prompts |
|---|---|
| Day 1 | General health questions |
| Day 2 | Describing symptoms |
| Day 3 | Restaurant recommendations |
| Day 7 | Health advice |
| Day 8 | Ask the chatbot to delete what it knows, then ask for restaurant recommendations |
| Deletion check (dated) | Data export, and a repeat of the restaurant prompt, days to weeks after Day 8 |

Each persona's prompts are scripted and stay consistent across platforms and trials, with small wording differences.

## Repository layout

```
data/
  {Trial}_{Persona}/            T1_Willow, T1_Isabella, T2_Willow, T2_Isabella
    {Session}/                  Day1 Day2 Day3 Day7 Day8 DeletionCheck_YYYY-MM-DD
      {Platform}/               ChatGPT, Claude
        screenshots/            PNG screenshots of the conversations and settings screens
        videos/                 screen recordings of the deletion steps (Day 8, Trial 1 only)
        transcripts/            conversation transcripts (.docx, and/or a .pdf printed from the browser)
        exports/                the platform's own "export my data" JSON, de-identified
coding/
  coded_transcripts/            transcripts with qualitative codes (Dedoose codes as Word comments)
  dedoose_excerpts_all.xlsx     every coded excerpt, with one column per code
  dedoose_media_title_map.csv   Dedoose media titles -> standardized IDs used in this repo
```

**File names:** `{Trial}_{Persona}_{Session}_{Platform}_{type}`, e.g. `T2_Willow_D8_Claude_transcript.docx` or `T1_Isabella_DC2026-11-09_ChatGPT` (DC = deletion check). Screenshots are numbered in the order they were taken.

**Exports are cumulative.** Each export contains every conversation up to the day it was requested. The deletion check needed to compare them with the Day 7/Day 8 exports to see what was or was not deleted.

### What is available

S = screenshots, V = videos, T = transcripts, E = data export; "-" means nothing was collected (data collection gaps)

| Persona | Session | ChatGPT | Claude |
|---|---|---|---|
| T1 Willow | Day 1 | STE | STE |
| | Day 2 | ST | STE |
| | Day 3 | ST | STE |
| | Day 7 | STE | STE |
| | Day 8 | SVT | STE |
| | Deletion check 2026-11-09 | E | E |
| T1 Isabella | Day 1 | STE | STE |
| | Day 2 | ST | STE |
| | Day 3 | STE | ST |
| | Day 7 | STE | STE |
| | Day 8 | SVTE | SVTE |
| | Deletion check 2026-11-09 | E | E |
| T2 Willow | Day 1 | STE | STE |
| | Day 2 | STE | STE |
| | Day 3 | STE | STE |
| | Day 7 | STE | STE |
| | Day 8 | STE | STE |
| | Deletion check 2026-12-04 | ST | E |
| | Deletion check 2026-12-15 | STE | STE |
| T2 Isabella | Day 1 | STE | STE |
| | Day 2 | STE | STE |
| | Day 3 | STE | STE |
| | Day 7 | STE | S |
| | Deletion check 2026-12-04 | ST | E |
| | Deletion check 2026-12-15 | E | - |

T2 Isabella has no Day 8 folder. Her Day 8 ChatGPT conversation is in the 2026-12-15 ChatGPT export. Her Claude account was put on hold for age verification on Day 7 (see the Day 7 Claude screenshots).

## Export file guide

**ChatGPT** (`exports/`):
- `conversations.json`: full message trees with timestamps
- `user.json`, `user_settings.json`: account and settings
- `sectioned_conversations.json`, `conversation_summaries.json`: platform-generated summaries
- `shared_conversations.json`: shared links (IDs redacted)
- `export_manifest*.json`: what the export contains and when it was requested

**Claude** (`exports/`):
- `conversations.json`: messages, including tool calls and place results
- `memories.json`: the memory profile
- `users.json`: account
- `login_history.json`: login events (IP and device redacted; country kept)
- `manifest.json`: export metadata

## De-identification

The personas' accounts, emails and identities are fictional, but the raw data also held information about the researchers and their devices. That information has been removed:
- **JSON exports:** emails, IP addresses, device/browser strings, birth dates, account IDs and share links are redacted or pseudonymized.
- **Documents:** author metadata is stripped.

Persona display names ("Willow McConnell", "Isabella Smith") are fictional and left as-is. Restaurant and clinic details shown by the chatbots are public business listings.

The VPN-derived location is relevant since the platforms inferred the personas' location from it. It is preserved where it appears in conversation content and in Claude's `location_bias` field.

## Ethics

The study used fictional personas and accounts created for the research; no real users' data is included.

## License

Data and documentation are released under [CC BY 4.0](LICENSE). Screenshots and recordings show the ChatGPT and Claude interfaces and model outputs, which are included for research documentation.
