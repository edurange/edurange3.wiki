# Migrating EDURange to React: Why?

EDURange is build on a hybrid system of various component software that serve various roles, and as of the beginning of this process, the rendering of webpages in users browsers was handled by a combination of Flask generating prepared HTML on the backend paired with jinja templates, which it then passed to the webserver. The HTML was in turn interpreted by jinja and the final webpage was presented to the user.

Lots of very good code and doubtless countless hours were put into this, however, there are many things that Flask->React can offer in terms of advantages to EDURange that Flask->Jinja can't.

### More secure variable passing 
The way that flask->jinja renders all webcontent ultimately involves the passing of HTML to the front end. This means that a simple inspection of the elements in any browser will show the variables openly in the HTML elements as properties. While this doesn't inherently mean a security vulnerability, it does mean that devs will have to be extra careful not to expose anything that could potentially lead to unexpected security issues.

React, on the other hand, allows for simple variable passing by way of imports or any number of other methods, which is more secure.  However, as always, **no high-security data should ever be stored long-term in the front-end or passed between components.**

### Ease of development

Put quite simply: the number of tools and quality of life features that are available through React make it an easy choice for scalable projects like EDURange. With react-router library, all of the front-end routing, logic, and rendering can be handled in-house by React. Database related functions and logic will be handled by React making queries to the back-end with very little changes to the back-end logic or the general function of the previous EDURange system other than a lightened load on the back-end due to React handling a majority of what Flask used to.

### Lightened load on server and general performance gains

As previously mentioned, if React is doing all of the rendering and routing in the browser, that means the server is doing less. And since the web-app's front-end is quite lightweight, this shouldn't really cause any issues as far as user experience. In general, this should increase the performance of the app quite a bit.

Ultimately, Jinja and React serve the same role but React does it a way that is more easy to scale, and being standard HTML/JavaScript, is much more approachable than Jinja for most people.  Cutting Jinja completely out of the loop and going to Flask/React is the way forward.