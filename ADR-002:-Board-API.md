# Authentication tool decision

## Status
In Progress

## Context
An API structure should be established for the `Board` model. Endpoints related to model's own requirements should be created and the methods, parameters and, if any, necessary headers of these endpoints should be given with this architectural decision.

***

**Boards Endpoints**

Unless developing locally, all API requests must be authenticated with a token generated in the `Easyretrospective` application.
`Boards endpoints` provides to member create a `board` with specific options, getting a specific board and show all boards for member or teams.

`GET /api/v1/members/<member_id>/boards` expects return all boards of user's.

`GET /api/v1/teams/<team_id>/boards/` expects return all boards of team's members.

`GET /api/v1/members/<member_id>/boards/<code>` expects return board with `code` and member's `member_id`.

`POST /api/v1/members/<member_id>/boards/` expects a create a board with `capacity`, `password` headers.

## Decision

Proposing

## Consequences

What becomes easier or more difficult to do because of this change?