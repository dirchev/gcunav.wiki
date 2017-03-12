# End to end feature development

Here is an example on how to implement a feature - including setting up the server side code + implementing the UI.

## Feature description

We are doing to create a room search feature. This is the `Get Place Information` use-case in our diagram

![Use case](http://i.imgur.com/50SMh4A.png)

Here is the user flow:

1. User goes to the home page or our web app
2. He types a string to the search place text box
3. User clicks submit
4. System generates a list of possible rooms
5. User is redirected to a page, showing all of the places matching his search query
6. User is able to click on one of the item in the list
7. User is redirected to a page, showing information about the place.

## Implementation Plan

1. We need to implement 3 UI components/pages:
  1.1 Place search text box
  1.2 Page, showing search results
  1.3 Page, showing place information
2. We need a storage (DB) which will have all of the places inside with their info
  **we are going to mock this for now. We will create a model for a `Place` but this will later be transformed to a DB query**
3. We need to create the search place API, which will take a search query and will list all places available
