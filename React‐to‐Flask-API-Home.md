
--Introduction--

I want to start the API wiki section with a hot take.  And that is to define an API in a way that many people might take issue with, but has helped me understand what the intent of an API was beyond the raw functions it carries out.  It is semi-metaphorical.

An API is, essentially, both a gatekeeper and a facilitator of some kind of function.  Often times, the function is to receive a request in some form and fulfill it with data, others times the function is to do some kind of backend logic upon request.  And of course, there are request denials.  That much is straightforward.

But actually, I think the most important quality of an API is to define what **can** be requested, and to abstract away all of the implementation from the user.  All they need to know is that they press button X and get result Y, which is the essence of API.

In this way, common things like smartphones or red box machines or even a basic car are essentially operated by way of API.  

The point of all this is that when we are defining API routes, the intent is to both grant powerful abilities to users, devs, and other pieces of our app, but also to restrict those powers to exactly the functionality they need and nothing more. And furthermore, to abstract away the implementation as much as reasonably possible (on the Flask end), not only for user experience, but for application safety and security.
--End Introduction--

  This Wiki section will include an example of a "single" API route from start to end.  
  
  Note: BluePrint (or Flask-BluePrint) is a library that does the backend routing in our app, but it runs in Flask, so when you see BluePrint, it is more-or-less synonymous with Flask when it comes to backend routing.
  
  The routes take this basic path:

      React -> Flask (authorization) -> DataBase (optional) -> React

  Normally, it would make sense to start "at the start", in React, but in this case I think it will be more clear if we start in Flask, and that's where I recommend you read first, with "Flask: Creating new Flask-BluePrint API routes" below.

  - [Flask: Creating new Flask-BluePrint API routes](https://github.com/edurange/edurange-flask/wiki/Flask:-Creating-new-Flask%E2%80%90BluePrint-API-routes)
  - [React: Making API Requests](https://github.com/edurange/edurange-flask/wiki/React:-Making-API-Requests)
  - [Flask: processing, and responding to API requests](https://github.com/edurange/edurange-flask/wiki/Front-End-Overview)
  - [React-Flask: User Identification && Auth (tokens)]
  - [Flask: DataBase Query CheatSheet](https://github.com/edurange/edurange-flask/wiki/Understanding-Flask)