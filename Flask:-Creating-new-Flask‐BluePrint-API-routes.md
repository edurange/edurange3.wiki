
When you're learning to create new API routes, you're probably going to feel intimidated to 'mess something up', but if you follow this guide, you'll see that, while it does take some time to get the hang of this stuff, mistakes can be rolled back by simply commenting out errant code, or at the very worst, disabling your 'views' file.

Speaking of `views` files, the first thing you will need to do is create a new views file of your own, where you will define your new routes.  The easiest way to do that is to simply copy paste from the original `public/views.py`, or from a template that you will find in this wiki or in the window below.  (note: Eventually, your routes should end up in the main views file, this duplicate strategy is for safe testing and development.)

After that, rename the file to something unique and brief that you will use as an extension for all of your 'mirror' files.  When I did this, I just slapped a `_sister` to the end of all my files and important variables where confusion might become an issue, so `csrf_token` became `csrf_token_sister`, `home.html` became `home_sister.html`, and `views.py` became `views_sister.py` (to be clear, when I say 'became' I mean I made an extra, not a replacement!).  By keeping a common naming convention like this, and using it any time there could be confusion, I had no problem confusing which file to use at which time.

By the end, your file should look about like this:
```
from flask_login import current_user, login_required, login_user, logout_user
from flask import (
    Blueprint,
    render_template,
    request,
    session,
    jsonify
)

from edurange_refactored.user.models import User,GroupUsers, ScenarioGroups, Scenarios, StudentGroups,  Responses, Notification
from edurange_refactored.extensions import db, csrf_protect

db_ses = db.session

blueprint_routing_sister = Blueprint('public_sister', __name__)

csrf_protect.exempt(blueprint_routing_sister)
```

  As you can see, the number of imports you should need at this point should be fairly low, and I think you'll find you won't need a lot more for most things apart from what's included here. That said, never forget you have the original `views.py` to lean on in case you're feeling like something is missing...

The first thing we need to do is declare a **new** BluePrint instance.  That's this line: ```blueprint_routing_sister = Blueprint('public_sister', __name__)``` Obviously you want to name it something else like earlier mentioned.  Where you see `public_sister`, that is the directory name I used for my extra file, but you can/probably should just leave it in the regular public folder. That's your call.

Next, we'll **import** the currently existing db session and make a reference of it with ```db_ses = db.session```. (you can use any name but that is our convention, so to keep things clear, that's recommended). You'll use this `db_ses` instance reference variable for all your database queries.

The next line is very important, and isn't as bad as it looks.  Basically, we have two different CSRF token schemes running currently, one for the legacy app, and one for Edurange-React.  This line will disable the protection that the legacy app will try to impose on your routes, which we don't want. ```csrf_protect.exempt(blueprint_routing_sister)```.  To be clear, your route will still be protected if you choose to do so by way of a CSRF token check (which you definitely should do for production, but is okay to skip for early development).  There will be a whole other section on tokens, though, so for now we just disable it and move on.

The next thing is to define our actual route.  Here is an example:

```
@blueprint_routing_sister.route("/home_sister/api/myAPIcall", methods=["POST"]
def myAPIcall():
    
    data = request.json
    userId = data["id"]

    databaseUser = db_ses.query(User).filter(User.id == userId).first()

    return jsonify(message: here's your user ID {userId})
```
Again, you will want to replace the `_sister` with your own unique extension and use the blueprint instance you declared earlier.  However, it is important that you do not use a route like this `/api/myApiCall` for legacy CSRF protection reasons.  It just won't work.  So just add any arbitrary route root name in front of it and you'll be fine.

In this simple API route, we access an object called `request`, which is semi-magical in the sense that it simply becomes available when a route request is made.  In any case, within the request are various 'categories' of data, including `headers` and `json`, the latter of which comes from the `body` of the incoming request.  Here, we want the JSON, so we access it with the `.json` extension.

Next, we pull the `id` property out of the json data (which is, as the name suggests, a JSON style unordered list object) and save it in a variable `userId`.

Next, a query is made to the User table, with filters to only return the user with the userId that was specified.

Finally, a 'jsonified' return is sent back to the requester (in JSON format). 

note: You should probably use POST for most of your routes unless there's a good reason.  While technically, GET requests are 'supposed' to be for getting non-user-specific and non-sensitive items, they are much more complicated because they don't generally include a request body, which means they also don't have any JSON to parse.

