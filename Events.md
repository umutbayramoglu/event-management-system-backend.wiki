### Event structure

All event objects have the following fields.

| Field           | Type                                                             | Description                                                               |
| --------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------- |
| id                  | long                                                       | Event  id 
| title               | string          | Event title  
| explanation         | string                                       |  Event explanation
| quota| int |  Event quota
| quota_status         | boolean                                      |  Whether quota is full or not.
| participant_count | int |  Participant count of event
| created_date | date |  Created date of event
| start_date | date |  Start date of event
| end_date| date |  End date of event.
| owner_user          | [user](#DOCS_RESOURCES_USER/user-object) object                  | Event's associated owner user.
|  questions | set of [event question](#DOCS_RESOURCES_USER/user-object) object                                                           | Asked questions about the event by the users.|
| poll       | [poll](#DOCS_RESOURCES_USER/user-object)                                                           | Event's associated poll.                                            |
| location | string  | Event location                                            |
| language      | string | Event language |
| has_registration_question| boolean| Event language |
| language      | string | Event language |
| registration_form_questions| set of [registration form question](#DOCS_RESOURCES_USER/user-object)                                                           | Event's associated registration form questions. 

### Sample Event JSON Object

```json
{
    "id": 9,
    "title": "Blockchain Eğitimi",
    "owner": {
        "id": 3,
        "username": "admin",
        "name": "Umut Emre",
        "surName": "Bayramoglu",
        "enrolledDate": "2020-08-26T22:07:26.590+00:00",
        "profilePic": "1.jpg",
    },
    "ownerName": "Umut emre",
    "explanation": "Explanation",
    "quota": 5,
    "startDate": "2020-08-19T21:00:00.000+00:00",
    "endDate": "2020-08-19T23:00:00.000+00:00",
    "location": "Ankara",
    "language": "Turkish",
    "img": "event3.jpg",
    "status": "active",
    "participantCount": 1,
    "hasRegistrationQuestion": false,
    "registrationFormQuestions": []
}
```

## Event Endpoints

### Get Event

```
GET /events/{eventId}
```

Returns [event](https://github.com/umutbayramoglu/event-management-system/wiki/Events#event-structure) object for given event id.


### Update Event

```
PATCH /events/{eventId}
```

Update event for given event id. Returns OK (200) as HTTP status on success.


### Delete Event

```
DELETE /events/{eventId}
```

Deletes event object for given event id. Returns OK (200) as HTTP status on success.


### Create Event
```
POST/events
```

Create new event with event object. Returns OK (200) as HTTP status on success.

### Get Event Participants
```
GET /events/{eventId}/participants
```

Returns set of [users](https://github.com/umutbayramoglu/event-management-system/wiki/API-Documentation#users) who participated in event with given id.

### Check If User Participated The Event Or Not.
```
GET /events/{eventId}/participants/{username}
```

Returns true if user participated the event with the given id, false otherwise.

### Get Participant's Enrolled Dates
```
GET /events/{eventId}/participants-by-date
```

Returns list of participant's enrolled dates to the event for given event id.

### Attend Event
```
POST /events/{eventId}/participants/{username}
```

Make attending operation for user with given username to event with given event id.

### Cancel Event Attendance
```
DELETE /events/{eventId}/participants/{username}
```
Cancel attendance for user with given username to event with given event id.