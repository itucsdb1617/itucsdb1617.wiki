![](http://i.hizliresim.com/aXOWWz.png)
# On milestone 4, i was again responsible with notifications page. What i have done is basicly:
## 1- Made Like and Reknot buttons active and working
To do this i have binded them using form, post request. Example:

`<form action="{{ url_for('site.notifications_page') }}" method="POST">
    <button class="btn dropdown-toggle" name="reknot" id="reknot" value="{{knot.knot_id}}" type="submit" style="background-color: #f5f8fa;">`

So the /notifications page can take two types of requests, first one is GET and second one is POST. whenever handler recieves a request for the notification page first it checks if it is a GET or POST request. After that, if it is a GET request it simply loads the page and renders. But if it is a POST request then handler checks the source of the request , by source what i ment is which button is clicked. Every button on every knot carries the knot_id of that one specific knot in the button's value. So when the button is clicked handler can access the button name and the value of the button.


## 2- Added SQL queries
Using SQL queries i have selected knots of the active user which have like number > 0 and knot number > 0
Also if user clicks like  button, python checks the like_reknot table to see if user already liked the knot or not. If user liked it already than dislikes the current like and DELETE'S FROM LIKE_REKNOT, and UPDATES KNOT'S LIKE_COUNTER. If not, INSERTS A TUPLE TO LIKE_REKNOT TABLE

### select_notifications function
This function was the only thing worth to explain in my opinion, it joins user table and knots table , and returns items that have like_counter or reknot_counter greater than 0. Then , it goes to like_reknot table and for the knots that have the owner id of active user, returns existing like_reknot notifications. After all is done, it combines both query results to create a notification object


### Ozan's parts:
* _notification.py_
* _handlers.notification.page()_
* _notification.html_

> I was a bit late to commit my work to github, so i when i get errors over and over i wasnt able to fix them on time. But the notifications page works just fine on my local database.


> Final edit: my teammate tolga noticed that i was pushing the user object instead of user id to my function so that was the reason my page wasn't working because on my local i was directly passing an integer so i didn't notice. I hope this still counts even if it is a bit late. I inserted few knots and like_reknot relations for account name: saykolover , password: notsafe . All buttons are actively working now.