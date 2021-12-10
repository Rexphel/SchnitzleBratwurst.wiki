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
### GET /api/version
Returns a json object with the versions except ReactJS

    {    
        express: "v1.1.1",
        mongo: "v2.2.2",
        node: "v3.3.3"
    }

_Only used internally but nice to have_
### POST /api/events
Add a new event. Returns an `id` of the created object.
### PUT /api/events/`eventId`
Update an existing event with `eventId`
Returns a boolean `done` which states if the update took place or not
### DELETE /api/events/`eventId`
Delete an existing event with `eventId`  
Returns a boolean `done` which states if the deletion took place or not
### DELETE /api/allevents
Deletes **all** events.  
Returns a boolean `done` which states if the deletion took place or not  
_Be careful.... You know why_
