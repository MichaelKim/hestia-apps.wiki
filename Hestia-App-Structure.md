All the apps for Hestia are located in the `apps` directory. The client and server side is split into their respective folders, `apps/client/APP_NAME` and `apps/server/APP_NAME`.

If you would like to add a README to your app, place it in the client folder to make it consistent with other apps.

# Client

Hestia uses iframes to load up apps. These iframes are pointed to the apps' client folder (e.g. `apps/client/Chat`), so anything located in the folder will be accessible to the client. This is where you should place required assets such as images or CSS files.

The HTML must be placed in a file named `index.html` in the root folder of the app.

In the HTML, you must include the `appHeader.js` setup file before any other JavaScript file. Similar to the server's `app` object, this file loads all the Hestia app functions, and without it, the client won't be able to communicate with the server.

    <script type="text/javascript" src="../appHeader.js"></script>

For now, the info box cannot be removed. On desktop, it is located on the top right of the screen. Make sure not to place any important elements behind it. On mobile, it occupies the top 10% of the screen. Hence, the app only has 90% of the screen's height to use.

# Server

The server folder should only contain one file: `server.js`. It should export one function that takes in one argument. All the app's code should be inside the function. Otherwise, some data may exist between app instances.

    function serverApp(app) {
        // ...
    }
    module.exports = serverApp;
    
    // OR
    
    module.exports = function(app) {
        // ...
    };

The argument of the function is the Hestia `app` object. Similar to the client's `appHeader.js` file, this object contains all Hestia functionality and is used to communicate with the server.