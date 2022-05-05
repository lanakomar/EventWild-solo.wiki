
## Home Page   `/api/events`
- `GET /` - return information about 18 newly created events
***

## Users   `/api/users`
- `POST /` - signup
***

## Session   `/api/session`
- `GET /` - restore user
- `POST /` - login
- `DELETE /` - logout
***
  
## Events   
`/api/events`
- `POST /` - create event
- `GET /:id` - get post with the id
- `PATCH /:id` - update post with the id
- `DELETE /:id` - delete an event
***

## Tickets
`/api/events/:id/tickets`
- `POST` - Reserve a ticket for an event
***
