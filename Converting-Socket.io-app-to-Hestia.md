Most of Hestia's APIs are based off of Socket.io, which makes it easy to migrate a pre-existing Socket.io app to Hestia. If anything, using Hestia should remove some of the boilerplate code to maintain sockets and players.

TL;DR:
- Replace Socket.io's `socket` object to Hestia's `app` object
- Remove Socket.io init code and move app init code to `app.connect` and `app.onload`
- Server-side: add `id` as first argument to `app.on`'s callback and `app.emit`
- Manage players with `app.joined` and `app.left`
- Clean up the app with `app.quit`

First things first: replace every instance of `socket` with `app`. We're working with Hestia now!

# Loading

Clients will automatically connect to the server once the user opens the app. Any Socket.io loading code on both client and server side can be effectively removed, e.g.: `socket = io()`.

App loading can be performed as soon as the client connects to the server, so any initializing code should be placed into `app.connect` and `app.onload`.

# HTML & CSS

All client resources can remain the same! This includes HTML & CSS files, images, audio, etc. Since Hestia loads the app in an iframe, the display will basically be the same as the standalone version. Any file in the app's client folder will be accessible to the client, so there shouldn't be any additional work needed.

# Server / Client Communication

Hestia's `app.on` and `app.emit` methods act very similar to Socket.io's counterparts. The only difference is for server-side, `app.on`'s callback takes the client's id as the first argument, and `app.emit`'s first argument is the client's id. Hestia keeps track of all the client's sockets for communication, and only provides their ids to the server. Hence, the server doesn't have to handle with sockets, only ids.

Also, `app.emitAll` is the equivalent of `io.sockets.emit`. Since this deals with all clients, no ids are explicitly needed to call it (like how no sockets are needed to call `io.sockets.emit`).

# Player Connection / Disconnection

# App Cleanup