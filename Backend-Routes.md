# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `channels`
* `GET /api/channels/channelId` - returns messages for the given channel (filtered by data/params)
* `GET /api/channels/:channelId/messages/:messageId` - returns message
* `POST /api/channels/:channelId/messages/new` - creates a message
* `PATCH /api/channels/:channelId/messages/:messageId` - edit a message
* `DELETE /api/channels/:channelId/messages/:messageId` - remove a message
