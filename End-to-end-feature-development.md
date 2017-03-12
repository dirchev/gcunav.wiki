Here is an example on how to implement a feature - including setting up the server side code + implementing the UI.

:warning: **see code edits here** https://github.com/dirchev/gcunav/pull/2/files

## Feature description

We are doing to create a room search feature. This is the `Get Place Information` use-case in our diagram

![Use case](http://i.imgur.com/50SMh4A.png)

Here is the user flow:

1. User goes to the home page or our web app
2. He types a string to the search place text box
3. User clicks submit
4. System generates a list of possible rooms
5. User is redirected to a page, showing all of the places matching his search query

## Implementation Plan

1. We need to create a page, showing a text box and a results of the search
2. We need a storage (DB) which will have all of the places inside with their info
  **we are going to mock this for now. We will create a model for a `Place` but this will later be transformed to a DB query**
3. We need to create the search place API, which will take a search query and will list all places available


# Implementation

## Place model

Lets first create `Place` model, which will represent the Place table in the DB. (but for now will have some dummy data)

We need to add the model in the `server/models` folder. Here is the new `server/models/place.js` file

```js
// dummy list of places
var places = [
  {
    id: 1,
    name: 'George Moore Cafe',
    description: 'Caffeteria which also has meal deals.',
    tags: ['coffee', 'caffeteria', 'meal deal', 'cafe']
  },
  {
    id: 2,
    name: 'George Moore Canteen',
    description: 'The one and only student canteen in GCU. Has options for breakfast and lunch and also offers a great coffee',
    tags: ['coffee', 'caffeteria', 'cafe', 'lunch', 'breakfast', 'canteen']
  },
  {
    id: 3,
    name: 'Saltire Centre Cafe',
    description: 'Caffeteria with option for a quick snack',
    tags: ['coffee', 'caffeteria', 'cafe', 'snack']
  }
]

module.exports = {
  search: function (query) {
    // make the search query lowercase (so the search is case insensitive)
    query = query.toLowerCase()

    // we want to use this query to match either one of the tags, the name or the description
    return places.filter(function (place) {
      // if the query is within the name
      if (place.name.toLowerCase().indexOf(query) !== -1) {
        return true
      }

      // if the query is within the descitption
      if (place.description.toLowerCase().indexOf(query) !== -1) {
        return true
      }

      // if the query is matching one of the tags
      if (place.tags.indexOf(query) !== -1) {
        return true
      }

      return false
    })
  }
}
```

We can see a dummy array of places. This will be used for now to mock the places in the system. Later this will be a DB connection and all places will be stored in SQL database. Each place has an `id`, `name`, `description` and an array of `tags`. 

Then we can see the `module.exports` part. This basically says this js file will export the object/function that is assigned to `module.exports` - in our case an object with `search` method. If you didn't get that [read this](https://www.sitepoint.com/understanding-module-exports-exports-node-js/)

The search function takes one parameter `query`. Then filters the places, executing a function for each place, testing if the `name`, `description` or `tags` match the `query` If the function returns `true` - the place will be included in the result, else it will not.

# Search Place API

Now we need to create the search API, which will take a query and will render a view, passing the places found.

We want it to be available on `example.com/search-places?text=<query goes here>`. So for example if the user searches for `cafe` the url will be `example.com/search-places?text=cafe`.

This means we need to handle a GET request (more on request types [here](http://learn.onemonth.com/understanding-http-basics)) with a query parameter called `text` on `/search-places`

So lets create the corresponding API file. It will be in `server/http/routes/search-place.js` and will look like:

```js
var Place = require('../../models/place.js')

module.exports = function (helpers) {
  return {
    'GET /': [
      function (req, res, next) {
        // get the text parameter
        var text = req.query.text || ''

        // get places by search text
        var places = Place.search(text)

        // choose the view and pass data
        res.view = 'search-place'
        res.viewData = {places: places, searchText: text}

        // go to the next handler
        next()
      }
    ]
  }
}
``` 

You can see on the 1st line we have required the `places.js` module we just created. I will skip the explanation of the `module.exports` purpose here, because it is not that important at the moment. The important part is the function passed to `GET /`.

```js
var text = req.query.text || ''
```

All of the query parameters are located in the `req.query` variable. This means that if we have for example `?name=Dimitar&age=21` the `req.query` will have 2 properties - `name` which will be `Dimitar` and `age` which will be `21`.

In our case the query part of the URL is `?text=something`, so in order to get the value of `text` we have to get `req.query.text`
The `|| ''` means `or ''` which specifies that if there is noting in the `text` property - we assume the search text is `''` (empty string). There is much more happening on a lower lever, but this is one way to specify a default value in JS. **When there is `''` for the text prop, the search method will return all of the places**

```js
var places = Place.search(text)
```

this is where we use the `search` function we have implemented in the `Place` module. We know that it returns an array of places, that match the `text` variable.

In order to transfer this information to the view, we first have to select which view will be rendered - lets call it `search-place` and the data that will be rendered `{places: places}` (and object, having one property `places`, which have the value of the places found).

and we are done with the server part!

# Implementing the UI

We need to implement the view, that will be used for place searching. We specified the name `search-place`, so we need to create a file `client/views/search-place.ejs`.

## The form

First, we need to create the search place form. Using [Bootstrap](http://getbootstrap.com) we have

```html
<div class="panel panel-primary">
  <div class="panel-heading">Search a place</div>
  <div class="panel-body">
    <form class="form" action="/search-place" method="GET">
      <div class="form-group">
        <input type="text" class="form-control" value="<%= searchText %>" name="text" placeholder="Search a place" />
      </div>
      <button type="submit" class="btn btn-primary">Search</button>
    </form>
  </div>
</div>
```

Which is basically a panel, containing the heading `Search a place` and a form with input and submit button. The value of the input is the search text (if there is one). Here is how it looks:

![screenshot](http://i.imgur.com/FBtRbto.png)

Everytime you type a text and press `submit` the page is changed to `search-query?text=<your text here>`, which for now renders the same page. So lets add a functionality to show the results

## Showing results

We can use Bootstraps' lists to show all of the results. We know that they are in a variable called `places`. Here is the updated panel:

```html
<div class="panel panel-primary">
  <div class="panel-heading">Search a place</div>
  <div class="panel-body">
    <form class="form" action="/search-place" method="GET">
      <div class="form-group">
        <input type="text" value="<%= searchText %>" class="form-control" name="text" placeholder="Search a place" />
      </div>
      <button type="submit" class="btn btn-primary">Search</button>
    </form>
  </div>
  <% if (typeof places !== 'undefined') { %>
    <div class="list-group">
      <% places.forEach(function (place) { %>
        <div class="list-group-item">
          <h4 class="list-group-item-heading"><%= place.name %></h4>
          <p class="list-group-item-text"><%= place.description %></p>
        </div>
      <% }) %>
    </div>
  <% } %>
</div>
```

And here are some screenshots:

![no search text](http://i.imgur.com/cUeCnSs.png)
![with search text](http://i.imgur.com/qXLfwue.png)
![with search text 2](http://i.imgur.com/NQL4RDP.png)
