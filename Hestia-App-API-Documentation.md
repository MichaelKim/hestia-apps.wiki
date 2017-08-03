Hestia provides a easy way for developers to create multi-user apps. To help, various functionality are provided through the `app` object.

The app's API's `on` and `emit` functions are based off of Socket.io's implementation of them. Except for some minor differences, you can expect them to work the same as well.

# Client

The client executes the app on an iframe, separating it from the rest of Hestia. The app has access to the iframe's DOM, and several functions to communicate with the server.

### DOM

Like regular JavaScript, the DOM is available through `document` and can be interacted with for each app, e.g. `document.getElementById`.

### API

`app.emit(eventName, [...args])`
- `eventName` (String)
- `args`

Emits an event with the specified name to the server. Additional parameters can be added.

    app.emit("foo");
    app.emit("hello", "world");
    app.emit("bar", 1, 2, [3], {4: '5'});

`app.on(eventName, callback)`
- `eventName` (String)
- `callback` (Function)

Adds an event handler with the specified name. When the server emits a matching event, `callback` will be run with the provided parameters.

    app.on("foo", function(bar) {
        console.log(bar);
    });
    app.on("data", function(a, b, c) {
        // ...
    });

`app.names()`
- Returns [ (String) ]

Returns a list of the players' names in the room as strings.

`app.joined = function(name) { ... }`
- `name` (String)

Runs when a new player joins the app, and passes the player's name as a parameter.

    app.joined = function(name) {
        console.log("Welcome " + name);
    };

`app.left = function(name) { ... }`
- `name` (String)

Runs when a player leaves the app, and passes the player's name as a parameter.

    app.left = function(name) {
        console.log("Goodbye " + name);
    };

`app.onload = function(data) { ... }`
- `data`

Runs when the client connects to the server, and provides any starting data.

It is not necessary to provide the list of player names as `app.names()` will automatically be set on connect.

    app.onload = function(data) {
        console.log(data); // {'foo': 'hello'}
    };

    // server:
    // app.onload = function() {
    //     return {'foo': 'hello'};
    // };

These values and events are reserved and should not be used.
- `app._ons`: functions for app.on
- `app._names`: names of players in room (access using `app.names()`)
- `app._joined`: updates player names on join, calls `app.joined()`
- `app._left`: updates player names on leave, calls `app.left()`
- `app.emit("_onload")`: run on app load
- `app.on("_connected")`: server response on load, provides names


# Server

### API

`app.emit(id, eventName, [...args])`
- `id` (String)
- `eventName` (String)

Sends an event with the specified name to the socket with the corresponding id. Additional parameters can be added.

    app.emit(id, "foo");
    app.emit(id, "hello", "world");
    app.emit(id, "bar", 1, 2, [3], {4: '5'});

`app.on(eventName, function(id, [...args]){ ... })`
- `eventName` (String)
- `id` (String)
- `args`

Adds an event handler with the specified name. When a client emits a matching event, the callback will be run with the client's socket `id` and any additional data.

    app.on("foo", function(id, bar) {
        console.log(bar);
        app.emit(id, "bar"); // can send event back to client
    });
    app.on("data", function(socket, a, b, c) {
        // ...
    });

`app.emitAll(eventName, [...args] )`
- `eventName` (String)

Sends an event with the specified name to all clients in the app. Additional parameters can be added.

`app.onload = function() { ... }`

Runs when the server app is loaded.

Note: Any code inside the server app will most likely be run before a client connects. For now, the `onload` function provides a simple way to organize initializing code.

    module.exports = function(app) {
        app.onload = function() {
            console.log('loaded!');
        };
        // ...
    };
    
    // vs

    module.exports = function(app) {
        console.log('loaded!');
        // ...
    };

`app.connect = function() { ... }`

Runs when a client is connecting to the app. Any returned value will be sent to the client.

It is not necessary to send a list of player names as it will be automatically done.

    app.connect = function() {
        return {
            'a': 'foo',
            'b': 'bar'
        };
    };

    // client:
    // app.onload = function(obj) {
    //     console.log(obj) // {'a': 'foo', 'b': 'bar'}
    //     // ...
    // };

`app.players = {socketId: {name: playerName, role: playerRole}, ...}`
- `socketId` (String)
- `playerName` (String)
- `playerRole` (Number)

An object that contains each client's name and role.

    // Get client info on event
    app.on("event", function(id) {
        var player = app.players[id];
        // ...
    });

    // Get list of player names
    var names = [];
    for(var id in app.players) {
        names.push(app.players[id].name);
    }

These values and events are reserved and should not be used.
- `app.on("_onload")`: client starts app
- `app.emit("_connected")`: server response on load, provides names
