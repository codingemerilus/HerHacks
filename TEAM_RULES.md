# Friendr Team Rules — Contributors and AI Assistants

These rules apply to all three team members and any AI assistant used during the hackathon. The goal is to build one working Friendr app, avoid conflicting changes, and keep integration simple.

## 1. Rules for everyone

1. **One shared project:** All contributors work in the same Base44 project and repository. Do not create separate apps or duplicate databases unless the team explicitly agrees.
2. **Follow the contract:** `docs/CONTRACT.md` (or the agreed repository location) is the source of truth for entity names, field names, data types, and status values.
3. **No unilateral schema changes:** Do not rename, remove, or change a shared field without telling the team and updating the contract first.
4. **Respect ownership:** Work primarily in your assigned feature area. Ask before editing another person's page, component, service, or shared configuration.
5. **Integrate early:** Keep the main branch or shared Base44 app usable. Share working progress at the scheduled integration checkpoints.
6. **Prefer working simplicity:** A small feature that works end-to-end is better than a large feature that is incomplete.
7. **Be honest about functionality:** Do not present mock data, placeholder buttons, or static mockups as completed backend functionality.
8. **Use fictional demo data:** Do not upload real student IDs, private student details, passwords, or personal contact information for the hackathon demo.
9. **Protect credentials:** Never paste API keys or secrets into source code, prompts, chat, screenshots, or commits. Use Base44's secret management or environment variables.
10. **Ask before destructive actions:** Do not delete entities, records, files, project settings, or another person's work without agreement.

## 2. Individual responsibilities

### Person A — Profiles and Find Friends

**Owns:**
- Profile creation and editing UI.
- Profile cards and Find Friends feed.
- Displaying interests and shared-interest indicators.
- Connecting profile screens to the shared `UserProfile` entity.
- Profile-related loading, empty, and error states.

**Must follow:**
- Use the exact `UserProfile` fields in `CONTRACT.md`.
- Do not create a second profile entity or duplicate profile data.
- Do not implement activity creation or the map unless the team explicitly reassigns that work.
- Coordinate with Person C before changing profile fields or authentication-related behavior.
- Use fictional users for testing.

**Definition of done:**
- A user can create or edit a profile.
- Profile information persists in Base44.
- Discovery cards show the agreed public fields and interests.
- Shared interests are displayed accurately.

### Person B — Activity Postings and Map

**Owns:**
- Activity creation form.
- Activity/postings feed and detail view.
- Map display and pins.
- Connecting the postings UI to the shared `ActivityPost` entity.
- Posting-related loading, empty, invalid-location, and error states.

**Must follow:**
- Use the exact `ActivityPost` fields in `CONTRACT.md`.
- Store latitude and longitude as numbers, not as a combined text string.
- Map pins represent selected meeting places, not a student's live location.
- Do not create a second activity/post entity.
- Do not build profile onboarding or Gemini matching unless the team explicitly reassigns that work.
- Use fictional and appropriate public meeting locations for testing.

**Definition of done:**
- A user can create an activity posting.
- The posting persists in Base44 and appears in the feed.
- A posting with valid coordinates appears in the correct map location.
- Missing or invalid coordinates do not crash the page.

### Person C — Shared Backend, Gemini, Integration, and QA

**Owns:**
- Initial shared Base44 entities and agreed field definitions.
- Shared data/permission configuration.
- Gemini recommendation or categorization service, if time permits.
- Deterministic recommendation fallback.
- Integration support and end-to-end testing.
- Tracking blockers and ensuring the demo path works.

**Must follow:**
- Create only the entities agreed in `CONTRACT.md`.
- Tell A and B when the shared entities and fields are ready.
- Do not silently rename or restructure fields after A and B start building.
- Keep AI output separate from authoritative database data.
- Validate Gemini output before the UI uses it.
- Do not make Gemini a dependency for core app functionality.
- Avoid taking over A or B's screens; help them integrate instead.

**Definition of done:**
- The shared entities are available to A and B.
- Permissions are configured as far as the MVP allows.
- Friend recommendations work with Gemini or the deterministic fallback.
- The full demo flow can be completed without manual database edits.

## 3. Rules for AI assistants

Every team member should give their AI assistant the relevant project context and follow these rules.

### Before making a change

1. Read `README.md`, `CONTRACT.md`, `WORK_SPLIT.md`, and this file when available.
2. Identify which contributor owns the requested feature.
3. Inspect the existing project structure and existing implementation before suggesting or generating files.
4. Confirm the actual Base44 entities, framework, file paths, and available integrations. Do not assume a library, API, command, or Base44 capability exists.
5. State which files or entities the proposed change will affect.
6. If a request conflicts with the contract or another person's ownership, flag the conflict and suggest the smallest safe alternative.

### While generating or editing code

1. Make the smallest change that completes the requested task.
2. Preserve existing working code, styles, naming, and project conventions.
3. Do not rewrite unrelated files, pages, or components.
4. Do not create duplicate entities, services, components, or routes when an existing one can be reused.
5. Use the exact contract field names and value types.
6. Do not invent data, API responses, environment variables, package names, or file paths.
7. Do not hardcode secrets, private data, or real student information.
8. Include input validation and useful error/empty/loading states where appropriate.
9. Do not add dependencies unless necessary; explain why a new dependency is required.
10. Do not claim that code was tested, deployed, or connected to Base44 unless that action was actually completed and verified.

### After making a change

1. Summarize what changed.
2. List the exact files or entities affected.
3. Explain any setup steps or secrets that the human must configure, without asking them to paste secrets into chat.
4. Identify anything that remains mocked, incomplete, or untested.
5. Provide a quick manual test for the contributor to run.
6. Flag any change that requires another teammate to update their work.
7. Do not commit, deploy, delete, or modify shared production data unless the human explicitly requests it.

### AI-specific technical rules

- Base44 is the app platform and shared data source. Do not assume a separate backend is needed.
- Gemini is used for optional recommendations or categorization. It must not decide permissions, verification status, or whether a person is safe or trustworthy.
- Never send student ID images, authentication tokens, email addresses, phone numbers, or precise live locations to Gemini.
- Treat model responses as untrusted input. Validate IDs against the candidate list and validate all structured output.
- If Gemini is unavailable, slow, or returns invalid output, use the deterministic shared-interest fallback described in `CONTRACT.md`.
- Never expose a Gemini API key in browser/client code. Use a secure server-side integration or platform secret facility supported by the actual project.
- Do not claim a student is verified unless the agreed verification workflow has actually verified them. Demo accounts must be labelled as demo/unverified.

## 4. Communication and handoff rules

When handing work to another teammate, provide:

```text
Feature:
What is complete:
Files/entities changed:
Fields or functions used:
How to test:
Known issues:
What I need from the next person:
```

When asking an AI assistant for help, include:

```text
My role:
Feature I own:
Relevant files:
Relevant contract entity/fields:
What currently works:
What I want changed:
Constraints:
```

If an issue affects shared data or another person's area, notify the team before changing it.

## 5. Definition of a safe integration

Before saying a feature is integrated, verify:

- [ ] It uses the agreed Base44 project.
- [ ] It follows `CONTRACT.md`.
- [ ] It does not duplicate another contributor's work.
- [ ] It handles loading, empty, and error states appropriately.
- [ ] It works with fictional demo data.
- [ ] It does not expose secrets or sensitive student information.
- [ ] Another teammate can understand how to test it.
- [ ] The shared app still runs after the change.

## 6. Conflict resolution

When two implementations or instructions disagree:

1. Pause changes to the disputed shared area.
2. Check `CONTRACT.md` and the ownership table in `WORK_SPLIT.md`.
3. Discuss the smallest change that keeps the app consistent.
4. Agree on the change as a team.
5. Update the contract/documentation first, then update the implementation.

**Final rule:** The AI assistant is a coding helper, not a project owner. The human contributor is responsible for reviewing changes, testing them, and coordinating with the other two team members.
