On milestone 4, i was again responsible with notifications page. What i have done is basicly:
## 1- Made Like and Reknot buttons active and working
To do this i have binded them using form, post request. Example:


`

<form action="{{ url_for('site.notifications_page') }}" method="POST">

    <button class="btn dropdown-toggle" name="reknot" id="reknot" value="{{knot.knot_id}}" type="submit" style="background-color: #f5f8fa;">

    <i type="button" class="glyphicon glyphicon-link" style="background-color: #f5f8fa;"> {{knot.reknot_number}}</i>

    </button>

</form>

`

2- Added SQL queries