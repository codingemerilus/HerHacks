# Friendr Shared Contract

This document is the shared agreement for data shapes, naming, ownership, and integration. **All three contributors should follow it.** If a change is needed, agree on it in the team chat and update this file before changing implementation.

## 1. Contract rules

1. Use the entity and field names below consistently. Do not create a second version of the same entity.
2. Use stable IDs for records. Never use a student's name as an ID.
3. Store timestamps in ISO 8601 format (UTC where possible). Display them in the user's local time.
4. Store map coordinates as numeric latitude and longitude. Do not store coordinates in a free-text field.
5. Keep exact/live location private. A posting location is a meeting place chosen for that activity, not the poster's current location.
6. Validate user input before saving. Treat Gemini output as untrusted and validate it against the same contract.
7. Keep authentication/authorization checks in the backend or Base44 security rules, not only in the UI.
8. If Base44 generates a different internal schema, map it to these logical fields in one shared service/helper rather than scattering field-name conversions throughout the app.
9. Do not commit secrets, real student ID images, or real personal data. Use fictional demo records.
10. If a feature cannot be completed, leave a clear TODO rather than silently changing the contract.

## 2. Naming conventions

- Entities: `UserProfile`, `ActivityPost`, `JoinRequest`.
- Fields: `camelCase`.
- IDs: `id` (string).
- Enumerated values: lowercase strings with underscores where needed.
- UI labels may be human-readable; persisted values should use the exact enum values below.

## 3. Logical schemas

These are logical application contracts. Translate them to the exact Base44 entity syntax used by the project.

### UserProfile

```json
{
  "id": "string",
  "authUserId": "string",
  "displayName": "string",
  "bio": "string",
  "university": "string",
  "studyLevel": "undergraduate | masters | phd | other",
  "program": "string",
  "studyYear": "string",
  "campusArea": "string",
  "interests": ["string"],
  "profileImageUrl": "string | null",
  "isStudentVerified": "boolean",
  "verificationStatus": "unverified | pending | verified | expired",
  "createdAt": "ISO-8601 string",
  "updatedAt": "ISO-8601 string"
}
```

Rules:
- `authUserId` links to the authenticated account and must be unique.
- `displayName`, `university`, and `studyLevel` are required for the MVP.
- `interests` is an array of short labels, e.g. `["music", "basketball", "studying"]`.
- `isStudentVerified` must not be set to `true` merely because a user typed a university name. If real verification is not implemented, use demo-only language and keep the status `unverified`.
- Never expose `authUserId` in public profile cards.

### ActivityPost

```json
{
  "id": "string",
  "creatorUserId": "string",
  "title": "string",
  "description": "string",
  "category": "study | food | sports | outdoors | arts | social | other",
  "university": "string",
  "meetingPlaceName": "string",
  "meetingPlaceAddress": "string",
  "latitude": "number",
  "longitude": "number",
  "startsAt": "ISO-8601 string",
  "participantLimit": "number | null",
  "status": "open | full | cancelled | completed",
  "createdAt": "ISO-8601 string",
  "updatedAt": "ISO-8601 string"
}
```

Rules:
- `creatorUserId` references `UserProfile.id`, not the authentication provider's raw ID.
- `title`, `category`, `meetingPlaceName`, `latitude`, `longitude`, and `startsAt` are required.
- Latitude must be between -90 and 90; longitude between -180 and 180.
- `participantLimit` is either `null` or a positive integer.
- `status` starts as `open`. Do not infer `full` unless participant tracking exists.
- Do not publish a student's live location. These coordinates represent the selected activity meeting place.

### JoinRequest

```json
{
  "id": "string",
  "activityPostId": "string",
  "requesterUserId": "string",
  "status": "pending | accepted | declined | cancelled",
  "createdAt": "ISO-8601 string",
  "updatedAt": "ISO-8601 string"
}
```

Rules:
- One user should not create multiple active requests for the same activity.
- The activity creator can accept or decline a request.
- A user cannot accept their own request.
- If join requests are not implemented in the MVP, omit this entity from the UI rather than inventing fake persistence.

## 4. Gemini response contract

Gemini is an assistant to the application, not the database. Use structured output and validate it before use.

### Suggested match response

```json
{
  "recommendedUserIds": ["string"],
  "reasonByUserId": {
    "user_id": "Shares interests in music and studying"
  }
}
```

Rules:
- Only return IDs from the candidate list supplied to Gemini.
- Do not ask Gemini to infer sensitive traits or make judgments about a person's character, safety, or trustworthiness.
- Do not use Gemini's output as an authorization decision.
- If the response is invalid, unavailable, or too slow, fall back to deterministic matching (e.g. count shared interests).

### Deterministic fallback

A simple MVP score can be:

```text
matchScore = number of shared interests
```

Optionally add a small bonus for the same university, but do not let the score imply friendship certainty. Show shared interests as the explanation.

## 5. Permissions and visibility

| Data / action | Expected rule |
|---|---|
| View public profile | Signed-in users only; show only public profile fields |
| Edit profile | Owner only |
| Create activity | Signed-in user with a profile |
| Edit/cancel activity | Creator only |
| View activity posts | Signed-in users; filter by university if desired |
| Request to join | Signed-in user; not the creator |
| Accept/decline request | Activity creator only |
| View private auth identifiers | Never in public UI |
| Student verification | Only trusted verification workflow can set verified |

Implement these rules using Base44's supported permission/security configuration. Frontend hiding alone is not access control.

## 6. API/service boundaries

Use one shared service layer for data operations where possible. Suggested function names:

```text
getCurrentUserProfile()
createOrUpdateProfile(profileInput)
listDiscoverableProfiles(filters)
getRecommendedProfiles(currentProfile)
listActivityPosts(filters)
createActivityPost(postInput)
createJoinRequest(activityPostId)
updateJoinRequestStatus(requestId, status)
```

Not every function must exist in the MVP. Keep function names and argument shapes consistent if multiple people call them.

## 7. Integration agreement

Before merging or connecting work, each contributor should confirm:
- The entity names and field names match this document.
- IDs refer to the correct entity.
- Empty and loading states are handled.
- Errors are surfaced rather than silently swallowed.
- The feature works with fictional demo data.
- No secrets or sensitive personal data are present.

**Change process:** propose the change in the team chat → agree on the new shape → update this contract → update the implementation. Do not make unilateral schema changes during integration.
