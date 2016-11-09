## Milestone 4: İlknur Meray
I have written insert, delete and select operations for USER_INTERACTION Table. This table keeps current user's followers and followings. These operations' functions is placed in interaction.py file. There is no update function for this table and its explanation also can be found in interaction.py file. I designed the home page. I wrote home_page and home_page_knots functions in handlers.py. Also, in home_page.html file, I made form connections between Knot, Delete Knot, Update Knot buttons and database. 

Section of home_page and home_page_knots functions can be seen below. 
- When request method is GET, all knots of user and his/her followings can be seen in home page.
- When request method is POST, this means user pressed buttons to perform addition, update or delete operations on her/his own knots. According to request of forms these operations is made. 

```
@site.route('/home/<int:user_id>', methods=['GET', 'POST'])
def home_page(user_id):
    user = UserDatabaseOPS.select_user_with_id(user_id)
    real_name = UserDatabaseOPS.select_user_name_surname(user.username)
    if request.method == 'GET':
        my_followings_id = InteractionDatabaseOPS.select_followings_from_user_interaction(user.id)
        my_followings_user = []
        my_followings_user.append(user)
        my_followings_knots = []
        my_temp_knot_list = KnotDatabaseOPS.select_knots_for_owner(user.id)
        for counter in my_temp_knot_list:
            my_followings_knots.append(counter)
        for index in my_followings_id:
            my_followings_user.append(UserDatabaseOPS.select_user_with_id(index))
            temp_knot_list = KnotDatabaseOPS.select_knots_for_owner(index)
            for element in temp_knot_list:
                my_followings_knots.append(element)
        return render_template('home_page.html', signedin=True, user=user, real_name=real_name, my_followings_knots=my_followings_knots, my_followings_user=my_followings_user)
    else:
        if 'add_knot' in request.form:
            KnotDatabaseOPS.add_knot(user_id, request.form['new_knot_content'], 0, 0, datetime.now().date().isoformat())
            return redirect(url_for('site.home_page', user_id=user.id))
        elif 'delete' in request.form:
            KnotDatabaseOPS.delete_knot(request.form['delete'])
            return redirect(url_for('site.home_page', user_id=user.id))
        elif 'update_knot' in request.form:
            KnotDatabaseOPS.update_knot(user.id, request.form['update_knot_content'], 0, 0, datetime.now().date().isoformat(), request.form['update_knot'])
            return redirect(url_for('site.home_page', user_id=user.id))


@site.route('/home/knots/<int:user_id>', methods=['GET', 'POST'])
def home_page_knots(user_id):
    user = UserDatabaseOPS.select_user_with_id(user_id)
    return render_template('home_page.html', signedin=True, user=user)
```

### Home page with all knots
![home-page-all-knots](https://cloud.githubusercontent.com/assets/16908453/20133731/68a9e7b0-a671-11e6-888a-aef6cf81cd9e.png)

### Addition of new knot
![addition-new-knot](https://cloud.githubusercontent.com/assets/16908453/20133735/6b1a7be0-a671-11e6-8d68-c712026edb0f.png)

### Update knot operation
![update-1](https://cloud.githubusercontent.com/assets/16908453/20133743/71074b5a-a671-11e6-88b9-c5d6753407ad.png)
![update-2](https://cloud.githubusercontent.com/assets/16908453/20133746/72a4ce92-a671-11e6-8c50-a900bcfc438d.png)

### Delete knot operation
![delete-button](https://cloud.githubusercontent.com/assets/16908453/20133738/6c312be6-a671-11e6-9774-f9db27085b8b.png)

### After delete operation
![delete-button-2](https://cloud.githubusercontent.com/assets/16908453/20133743/71074b5a-a671-11e6-88b9-c5d6753407ad.png)


