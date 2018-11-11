# Backend routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### users
* `GET /api/users` - returns the user information of displayed decks and for the User Search feature
* `POST /api/users` - sign up
### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### decks 
* `GET /api/decks` - return relevant decks (filtered by data/params)
* `GET /api/decks/:id` - return a deck
* `POST /api/decks` - create a deck
* `PATCH /api/decks/:id` - edit a deck
* `DELETE /api/decks/:id` - remove a deck
### cards
* `GET /api/decks/:deck_id/cards` - returns relevant cards (filtered by data/params)
* `GET /api/cards/:id` - return relevant cards for a deck
* `POST /api/decks/:deck_id/cards` - create a card inside of a deck
* `PATCH /api/cards/:id` - edit a card
* `DELETE /api/cards/:id` - remove a card