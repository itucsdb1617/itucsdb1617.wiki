![](http://i.hizliresim.com/aXOWWz.png)
# On milestone 4, i was again responsible with notifications page. What i have done is basicly:
## 1- Made Like and Reknot buttons active and working
To do this i have binded them using form, post request. Example:

`<form action="{{ url_for('site.notifications_page') }}" method="POST">
    <button class="btn dropdown-toggle" name="reknot" id="reknot" value="{{knot.knot_id}}" type="submit" style="background-color: #f5f8fa;">`


## 2- Added SQL queries
Using SQL queries i have selected knots of the active user which have like number > 0 and knot number > 0
Also if user clicks like  button, python checks the like_reknot table to see if user already liked the knot or not. If user liked it already than dislikes the current like and DELETE'S FROM LIKE_REKNOT, and UPDATES KNOT'S LIKE_COUNTER. If not, INSERTS A TUPLE TO LIKE_REKNOT TABLE