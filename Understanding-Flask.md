
As with any real website, EDURange has both a back-end server and a front-end server.  To put it another way, there are two primary 'access points' that when queried, will return some kind of response.  In reality, the front-end is also accessed through the back-end, but we will get into that later.  

<img src="https://www.seobility.net/en/wiki/images/0/04/Frontend-vs-Backend.png" width="400" >

## The Front End

EDURange currently uses a Flask->Jinja rendering scheme, which was almost entirely server-side-rendered in Flask, but is moving to Flask->React, which is almost entirely browser-side rendered.  In addition, React with react-router is able to handle any front-end routing that we want it to, taking all of the load off the back-end in terms of fetching basic webpages.  This leaves the only jobs left for Flask routing being to serve up the initial HTML that React injects itself into, and responding to queries from the React front-end by accessing the db or other more sensitive data, and passing it back to the front-end as appropriate.

## The Back End

This is where Flask comes in.  

to be continued...
