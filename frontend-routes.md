frontend routes

* `Root`
   * `App`
     * `NavBar`
     * (main component goes here)
     * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `DeckIndex`
    * `CardShow`
* `/users/:userId`
  * `ProfileComponent`
  * `DeckIndex`
    * `CardShow`
* `/decks/new`
  * `ChirpForm`
* `/decks/:deckId`
  * `DeckShow`
* `/decks/:deckId/edit`
  * `DeckForm`