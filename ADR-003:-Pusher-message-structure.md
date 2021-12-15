# Pusher message structure

## Status
In Progress

## Context
Pusher Channels provides realtime communication between servers and apps. This library, which we will use both on the back-end and front-end, will provide instant feedback for the users. After each action the user takes in the interface, the user should see the result of the action, without having to refresh the page. For this reason, a separate message structure should be created for each of the following situations. Situations on which a message structure will be established;

***

* #### Dashboard page when new board is created

Users as clicked `Create Board` button client sends to request `POST /api/v1/member/<member_id>/boards` endpoint on back-end application.

> Trigger function
```bash
Event: `board-created`, Channel: `board-code`

Payload:
{
    "code": "bNJeAmRj",
    "columns": [
        {
            "cards": [],
            "id": 201,
            "name": "What went well"
        },
        {
            "cards": [],
            "id": 202,
            "name": "What didn't go well "
        },
        {
            "cards": [],
            "id": 203,
            "name": "To improve"
        }
    ],
    "date": "2021-12-15T20:01:53.801041",
    "member_id": 1,
    "name": "Retro 15/12/21",
    "team_id": null
}
```

* #### Dashboard page when board name is updated
Users as clicked `Textbox` and renamed `board name` client sends to request `PUT /api/v1/member/<member_id>/boards/<code>/name` endpoint on back-end application.

> Trigger function
```bash
Event: `board-updated`, Channel: `board-code`

Payload:
{
    "name": "Retro 16/12/21",
}
```

* #### Dashboard page when board is deleted
Users as clicked `Delete` button, client sends to request `DELETE /api/v1/member/<member_id>/boards/<code>` endpoint on back-end application.

> Trigger function
```bash
Event: `board-deleted`, Channel: `board-code`

Payload:
{
    "code": "bNJeAmRj",
    "columns": [
        {
            "cards": [],
            "id": 201,
            "name": "What went well"
        },
        {
            "cards": [],
            "id": 202,
            "name": "What didn't go well "
        },
        {
            "cards": [],
            "id": 203,
            "name": "To improve"
        }
    ],
    "date": "2021-12-15T20:01:53.801041",
    "member_id": 1,
    "name": "Retro 15/12/21",
    "team_id": null
}
```

* #### Board page when new column is added
Users as entered `New column` name and clicked add button client sends to request `POST /api/v1/member/<member_id>/boards/<code>/columns` endpoint on back-end application.

> Trigger function
```bash
Event: `column-created`, Channel: `board-code`

Payload:
{
    "cards": [],
    "id": 204,
    "name": "WHY"
}
```

* #### Board page when column name is updated
Users as entered `New column` name and pressed enter client sends to request `PUT /api/v1/member/<member_id>/boards/<code>/columns/<column_id>/name` endpoint on back-end application.

> Trigger function
```bash
Event: `column-updated`, Channel: `board-code`

Payload:
{
    "name": "WHY NOT"
}
```

* #### Board page when column is deleted
Users as clicked Delete button on `Column` card client sends to request `DELETE /api/v1/member/<member_id>/boards/<code>/columns/<column_id>` endpoint on back-end application.

> Trigger function
```bash
Event: `column-deleted`, Channel: `board-code`

Payload:
{
    "cards": [],
    "id": 204,
    "name": "WHY"
}
```

* #### Board page when new card is created
Users as entered `Comment` and pressed enter client sends to request `POST /api/v1/member/<member_id>/boards/<code>/columns/<column_id>/cards` endpoint on back-end application.

> Trigger function

```bash
Event: `card-created`, Channel: `board-code`

Payload:
{
    "column_id": 198,
    "content": "That's not me",
    "id": 151,
    "member_id": 1
}
```

* #### Board page when card is updated
Users as entered new `Comment` on the same card and pressed enter client sends to request `PUT /api/v1/member/<member_id>/boards/<code>/columns/<column_id>/cards/<card_id>/content` endpoint on back-end application.

> Trigger function

```bash
Event: `card-updated`, Channel: `board-code`

Payload:
{
    "content": "That's me",
}
```

* #### Board page when card is deleted
Users as clicked `Delete` button on card client sends to request `DELETE /api/v1/member/<member_id>/boards/<code>/columns/<column_id>/cards/<card_id>` endpoint on back-end application. The route's, `delete_card_by_id`, function triggers `card-deleted` event with `board-code` channel and sends deleted **`Card`** payload. Then `card` component `componentDidMount` function subscribe to `board-code` channel where was triggered from back-end application and bind `card-deleted` event.

> Trigger function

```bash
Event: `card-deleted`, Channel: `board-code`

Payload:
{
    "column_id": 198,
    "content": "That's not me",
    "id": 151,
    "member_id": 1
}
```

## Decision
Proposing

## Consequences

What becomes easier or more difficult to do because of this change?