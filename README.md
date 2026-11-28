# WhereUat

<img width="752" height="909" alt="Screenshot 2026-11-28 at 5 33 02 PM" src="https://github.com/user-attachments/assets/3d540ecb-172f-4e8d-a853-243b653c3394" />
<img width="763" height="848" alt="Screenshot 2026-11-28 at 5 32 49 PM" src="https://github.com/user-attachments/assets/f205a11b-47bd-45d6-8b0e-3b795b3cd280" />
<img width="768" height="897" alt="Screenshot 2026-11-28 at 5 32 29 PM" src="https://github.com/user-attachments/assets/a5e987f2-ee87-41de-b38f-218c0d0432cf" />


**Find your people. Find your plans. Find your community.**

WhereUAt is a university-focused social app that helps students meet people with shared interests and discover nearby activities. Students create profiles, browse recommended connections, and post plans such as study sessions, sports, or exploring a local café.

> **Hackathon MVP:** Build a working student profile flow, interest-based friend discovery, and activity postings displayed on a map. Treat messaging, automated check-ins, and yearly re-verification as stretch goals unless the core experience is complete.

## Problem

Starting university can make it difficult to meet people outside existing classes, residences, or friend groups. Students may want company for everyday activities but have no simple way to find other students nearby who are interested.

## Solution

Friendr connects students through two complementary experiences:

1. **Find Friends** — discover students using shared interests and university context.
2. **Find Postings** — discover and join activities posted by other students, with locations shown on a map.
3. **Messages** — a planned space for conversations and coordination; implement only if time allows.

## Core features

### MVP
- Create a student profile with name, short bio, university, study level, program/year, general campus area, and interests.
- Browse student profiles and see shared interests.
- Create an activity posting with a title, description, category, date/time, location, and optional participant limit.
- Browse activity postings and view their locations on a map.
- Request to join an activity, or otherwise express interest using the simplest working interaction supported by the build.

### Stretch goals
- Direct messages and activity group chats.
- Friend Check-In reminders after meeting someone.
- Yearly student-status re-verification.
- More advanced Gemini-powered recommendations and posting categorization.

## Technology

- **Base44:** application UI, data entities, authentication, and backend workflows.
- **Gemini:** optional AI assistance for matching/categorizing. The app must still work if Gemini is unavailable.
- **Maps provider / Base44-supported map integration:** display activity locations. Confirm the provider and API requirements before implementation.

Keep secrets and API keys in environment variables or the platform's secret manager. Never commit credentials, student ID images, or private student information.

## Repository structure

Adapt this to the actual Base44 export/repository layout. Keep ownership clear and avoid creating duplicate implementations.

```text
.
├── README.md
├── docs/
│   ├── CONTRACT.md
│   └── WORK_SPLIT.md
├── src/                    # or Base44-generated app structure
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── ...
└── ...
```

## Getting started

1. Clone the repository.
2. Open the project in the Base44 workspace or the framework/runtime used by this repository.
3. Configure required environment variables using the local example file, if provided.
4. Start the development server using the command defined by the generated project (check `package.json` or Base44 project instructions).
5. Test the main flow: create a profile → discover students → create a posting → see the posting on the map.

Do not invent or assume a start command. Add the confirmed command here once the project scaffold is created.

## Gemini integration principles

- Use Gemini for recommendations or categorization, not as the source of truth for users, profiles, locations, or permissions.
- Pass only the minimum profile data needed; do not send student ID images, email addresses, phone numbers, or exact live locations.
- Treat model output as untrusted. Validate it against the schema before saving or displaying it.
- Provide a deterministic fallback, such as shared-interest counts, if the API fails or exceeds the time budget.
- Never expose a Gemini API key in client-side code.

## Privacy and safety

- Ask for a general campus area or approximate meeting point; do not display a student's live location.
- Show only profile fields that the student has chosen to make visible.
- Do not store student ID images unless absolutely required. For a hackathon demo, prefer a clearly labelled mock/demo verification flow over collecting real identity documents.
- Include basic block/report controls if feasible; at minimum, do not imply that profiles are fully verified if they are not.
- Use public, well-lit campus or public meeting locations for demo activity examples.
- Make participation requests optional and let the posting owner accept or decline them.

## Demo checklist

- [ ] A user can create or edit a profile.
- [ ] Profile interests are saved and displayed.
- [ ] Friend discovery shows relevant profiles and shared interests.
- [ ] A user can create an activity posting.
- [ ] The posting is saved and appears in the postings feed.
- [ ] The posting has a valid map location and appears on the map.
- [ ] Empty, loading, and error states are understandable.
- [ ] No API keys or real student identity documents are committed.
- [ ] Demo data is clearly fictional.

## Team workflow

See [`docs/WORK_SPLIT.md`](docs/WORK_SPLIT.md) for the five-hour work plan and ownership, and [`docs/CONTRACT.md`](docs/CONTRACT.md) for shared schemas and integration rules.
