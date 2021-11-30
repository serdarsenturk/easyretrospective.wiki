# Authentication tool decision

## Status
In Progress

## Context
An API structure should be established for each of the `Member` and `Board` models. Endpoints related to each model's own requirements should be created and the methods, parameters and, if any, necessary headers of these endpoints should be given with this architectural decision.

**Member Endpoints**

Unless developing locally, all API requests must be authenticated with a token generated in the `Easyretrospective` application.
`Member endpoints` provides to member's change his/her `name`, update `password` or `mail` and access their `boards`.

`GET api/v1/members/<code>` expects a user details via `code` parameter

`PUT api/v1/members/<code>/name` expects a change the user's name via `code` and `name` parameter

`PUT api/v1/members/<code>/password` expects a change the user's password via `code` parameter and validation with Firebase

`PUT api/v1/members/<code>/mail` expects a change the user's via `code` and `mail`parameter


***

**Board Endpoints**

Unless developing locally, all API requests must be authenticated with a token generated in the `Easyretrospective` application.
`Board endpoints` provides to member create a `board` with specific options, getting a specific board and show all boards.

`GET api/v1/boards/<code>` expects a board details via `code` parameter

`GET api/v1/boards/` expects return all boards of user's.

`POST api/v1/boards/` expects a create a board with `board_capacity`, `board_password` headers.



## Decision

Proposing

## Consequences

What becomes easier or more difficult to do because of this change?