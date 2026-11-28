# Friendr Work Split — 3 People, 5 Hours

## Goal

Ship one coherent, demonstrable MVP with minimal overlap:

1. Student profiles and friend discovery.
2. Activity creation and browsing.
3. Map display for activity locations.

Use Base44 for the app/data/backend and Gemini only where it adds value without blocking the core flow.

## Ownership boundaries

| Contributor | Owns | Does not own |
|---|---|---|
| **Person A — Profiles & Discovery** | Profile creation/editing, profile cards, interests, friend discovery feed, shared-interest display | Activity posting forms, map, global schema changes |
| **Person B — Activities & Map** | Activity create form, postings feed, map integration/pins, activity detail view | Profile onboarding, Gemini matching logic |
| **Person C — Integration, Gemini & QA** | Base44 project setup, shared data entities/security, Gemini recommendation service or deterministic fallback, integration, end-to-end testing, demo flow | Rebuilding A/B's screens without agreement |

**Important:** Person C owns the shared contract and integration, but everyone must follow `CONTRACT.md`. Person C should not become the only person who can run or understand the project.

If Base44 requires one person to make schema changes, Person C creates the agreed entities first, then A and B build against them. Avoid parallel edits to the same entity definitions.

## Five-hour schedule

### 0:00–0:25 — Agree and scaffold

**Everyone**
- Read `README.md` and `CONTRACT.md`.
- Confirm the exact Base44 project and repository structure.
- Agree on the three MVP flows and field names.
- Create fictional demo data only.

**Person A**
- Sketch the profile and discovery screens.
- Confirm the profile fields used by the UI.

**Person B**
- Sketch the posting form, feed, and map states.
- Confirm the required map fields.

**Person C**
- Set up/confirm the Base44 project and repository.
- Create the shared entities and permissions from `CONTRACT.md`.
- Share the exact entity names and field names with A and B.

### 0:25–2:00 — Build independently

**Person A**
- Build profile creation/editing.
- Build student profile cards and discovery feed.
- Show shared interests using the contract's `interests` field.
- Use static/mock recommendations if the service is not ready.

**Person B**
- Build activity creation form and postings feed.
- Add map pins using `latitude` and `longitude`.
- Build a simple posting detail view.
- Use fictional locations and verify that missing coordinates do not crash the map.

**Person C**
- Build a small recommendation service using Gemini structured output if practical.
- Implement deterministic shared-interest matching as the fallback.
- Configure permissions and seed a small set of fictional profiles/posts.
- Prepare integration and test checklist.

### 2:00–2:15 — Integration checkpoint

**Everyone**
- Stop adding new features.
- Connect each screen to the agreed entities.
- Check naming and ID references against `CONTRACT.md`.
- Identify blockers immediately.

**Integration rule:** A and B own their screens; C owns shared data/service integration. If a shared file needs changing, discuss it first.

### 2:15–3:45 — Complete end-to-end flows

**Person A**
- Connect profile UI to saved profile data.
- Ensure interests persist and appear on discovery cards.
- Add basic empty/loading/error states.

**Person B**
- Connect posting form and feed to saved activity data.
- Ensure saved posts appear on the map.
- Add category/date filters only if the core map works.

**Person C**
- Connect recommendations to A's discovery feed.
- Verify Base44 permissions and data access.
- Help resolve integration issues; avoid starting a separate feature.

### 3:45–4:30 — Freeze features and test

**Everyone**
- No new features after this point.
- Test the complete demo path with fictional accounts/data.
- Fix crashes, broken links, schema mismatches, and confusing states.

**Person A:** test profile creation, editing, and discovery.

**Person B:** test activity creation, feed, and map pins.

**Person C:** test permissions, recommendation fallback, and the complete flow from profile to joining/discovering a posting.

### 4:30–5:00 — Demo preparation

**Everyone**
- Prepare a short, repeatable demo.
- Confirm the app opens and seeded data exists.
- Remove debug UI and obvious placeholder text.
- Make clear which features are implemented and which are future work.

**Suggested demo sequence**
1. Create or open a fictional student profile with interests.
2. Show recommended students and shared interests.
3. Create a study or social activity.
4. Open the postings tab and show the activity on the map.
5. Explain Gemini's role and show the fallback if live AI is not reliable.

## Communication and Git rules

- One owner per feature area; ask before editing another person's files.
- Commit small, working changes frequently.
- Use clear commit messages, e.g. `feat: add profile discovery cards`.
- Avoid multiple people editing the same page/component at once.
- Agree on schema changes before implementation; update `CONTRACT.md` first.
- Integrate early (at the 2-hour mark), not in the final 10 minutes.
- Keep the main branch runnable. Use short-lived branches if the team is comfortable with Git.
- If a feature is blocked for more than 10 minutes, switch to the simplest working fallback and tell the team.

## Scope cuts if time is running out

Cut in this order:
1. Direct messages.
2. Friend Check-In notifications.
3. Yearly verification workflow (use a clearly labelled demo/unverified state).
4. Advanced Gemini personalization.
5. Filters and visual polish.

Do **not** cut the core profile flow, activity creation, or map display. If the map provider is blocked, show a clearly labelled fallback list with location details and explain the integration limitation; do not pretend a static mock is live map functionality.

## Definition of done

- [ ] A student can create a profile with interests.
- [ ] Discovery displays profiles and shared interests.
- [ ] A student can create an activity posting.
- [ ] The posting appears in the postings feed.
- [ ] The posting appears at the correct location on the map.
- [ ] The app uses the agreed shared entity names and fields.
- [ ] The demo uses fictional data and no exposed secrets.
- [ ] The team can complete the demo flow without manual database edits.
