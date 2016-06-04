## Controller
`controllers/watchlists.js`
* POST to /watchlist
  * event_id
  * status = [`attend`, `watch`] are enum'd in DB, `remove` is used by controller to remove instead of add
  * (user_id from session)
* XHR+NOJS compatible 

## Model
`models/watchlist.js`

## View
Loaded in `views/event.jade`
AJAX code in `public/js/watchlists.js`