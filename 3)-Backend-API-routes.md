
## Home Page   
`/api/events`
- `GET /` - return information about 18 newly created events
***

## Users   
`/api/users`
- `POST /` - signup
- `GET /:id/tickets` - get all reserved tickets for a particular user
- `Get /:id/events` - get all events for a particular user
***

## Session   
`/api/session`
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
- `POST /:id/tickets` - Reserve a ticket for an event
***

## Tickets
`/api/tickets`
- `DELETE /` - Cancel reservation for an event
***

## Categories
`/api/categories`
- `GET /` = get all categories of events
