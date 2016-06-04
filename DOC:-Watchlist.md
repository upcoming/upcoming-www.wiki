## Controller
`controllers/watchlists.js`
* POST to /watchlist
  * event_id
  * action = [attend, remove]
  * (user_id from session)
* XHR+NOJS compatible 

## Model
`models/watchlist.js`

## View
Loaded in `views/event.jade`
AJAX code in `public/js/watchlists.js`