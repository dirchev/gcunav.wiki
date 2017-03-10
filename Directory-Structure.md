# Directory Structure

```
├── client
    ├── pages
    └── js
├── public
├── lib
├── node_modules
└── server
    ├── http
    │   ├── helpers
    │   └── routes
    └── models
```

# `client` - the front-end

Client folder represents the front-end of the application

## `client/pages` - the markup

This folder contains a number of **templates** which will represent the different pages in the application. For example `landing.html` will be returned on the `/` route.

## `client/js` - the front-end javascript

This folder contains the js SPAs (single page applications). The will be later included in the **templates** via `<script>` tag and will make the front-end more dynamic.

# `public` - assets

Contains all of the assets **this folder is served directly to the user**. For example logos, pictures, fonts, etc.

# `lib` - libraries

Useful libraries, which will build the templates, load the API endpoints and helpers, etc.

# `server` - server logic

Contains the server logic like models and API endpoints.

## `server/http` 

Contains the `http` API of the server. Here all of the routes are declared.

### `server/http/helpers`

These are the http helpers. A number of files, which can be later reused in the routes declaration. For example we can create a `allowAdminsOnly` helper, which when used in a route will make this route accessible to logged admins only.

### `server/http/routes`

This is the endpoint declaration folder. Different file names and folders declare different paths.

For example if we have `server/http/routes/welcome.js` file with the content:

```js
module.exports = function (helpers) {
  return {
    'GET /': function (req, res, next) {
      res.body = 'Welcome to our website'
      next()
    }
  }
}
```

every time when user hits `example.com/welcome` he/she will see the text `Welcome to our website