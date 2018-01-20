This method is used to initialize a new instance of the SteemConnect library with a given parameters.

````js
let steemit = new sc2.Initialize({
    app: 'name of the app', // replace this with the name of your app
    callbackURL: 'http://localhost:8100', // Url just for testing
    accessToken: '',
    scope: ['vote', 'comment'],
});
````