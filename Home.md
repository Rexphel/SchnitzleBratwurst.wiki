# API Calls

## Body / event structure
    {
        "_id": "MongoDB ObjectId",
        "title": "MyTitle",
        "message": "Event description",
        "date": "HH:MM-DD.MM.YYYY",
        "duration": "HH:MM"
    }

## Error structure
    {"error": "ErrorMessage", errorCode: 000}
Note, that the errorCode is optional and is only rarly transmitted

## HTTP Methods
### GET /api/events
Returns all events
### GET /api/events/`eventId`
Returns infos of the event with ´eventId´
### GET /api/eventcount
Returns the number of events
### POST /api/events
Add a new event
### PUT /api/events/`eventId`
Update an existing event with `eventId`
Returns a boolean `done` which states if the update took place or not