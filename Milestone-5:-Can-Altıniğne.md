## Milestone 5: Can Altıniğne

I have 6 tables, 
* USERS and USER_DETAIL tables are connected with USERNAME attribute
* USER_DETAIL and CITIES tables are connected with CITY_ID attribute
* ITEMS and CURRENCIES tables are connected with CURRENCY_NAME attribute of CURRECIES table
* SALES table is connected with ITEMS table with ITEM_ID, connected with CITIES table with CITY_ID and connected with USERS with SELLER_ID

* Add - Delete - Update - Select operations are added for these tables in sales.py, currency.py, city.py and user.py files

* I have changed user detail update and delete section in profile page for this homework. In old times it just update the name but when our detail table come update operations for linked tables (USERS, USER_DETAIL) changed.

* I also create sales page for Knitter and this page contains sales, items, currencies and cities operations.


```python
@site.route('/', methods=['GET', 'POST'])
def login_page():
    global current_user
    global current_user_real_name

    current_user = None

    if request.method == 'GET':
        return render_template('login_page.html', signedin=False)
    else:
        if 'Login' in request.form:
            user = UserDatabaseOPS.select_user(request.form['knittername'])

            if user and user != -1:

                if request.form['knotword'] == user.password:
                    current_user = user
                    real_names = UserDatabaseOPS.select_user_name_surname(user.username)

                    if real_names and real_names != -1:
                        current_user_real_name = real_names

                    return redirect('user_profile')

        return render_template('login_page.html', error=True, signedin=False)
```

Let us do it step by step:
<br /><br />
1) In the login page we are trying to log in
![1-2](https://cloud.githubusercontent.com/assets/16434951/19980974/10015030-a211-11e6-9121-fa9d0d5c0cc2.png)

2) When we click the button select_user function returns -1 since there is no user like us. So we see the error message in red alert box.
![2-2](https://cloud.githubusercontent.com/assets/16434951/19980979/11bbae34-a211-11e6-9d02-7ab636c85b51.png)

3) Then we click the Click Here! link and it sends us to sign-up page.
![3-2](https://cloud.githubusercontent.com/assets/16434951/19980988/14f2eebe-a211-11e6-860e-2b45b24abc99.png)

4) When we enter the information after clicking the button, since select_user function returns -1, add_user function in else section works and our user is added to database and it sends us to login page
```python
@site.route('/signup', methods=['GET', 'POST'])
def signup_page():
    if request.method == 'GET':
        return render_template('signup_page.html', signedin=False)
    else:
        if 'signup' in request.form:
            user = UserDatabaseOPS.select_user(request.form['knittername'])

            if user and user != -1:
                if user.username == request.form['knittername']:
                    return render_template('signup_page.html', samename=True)
            else:
                UserDatabaseOPS.add_user(request.form['knittername'], request.form['inputPassword'],
                                         request.form['profile_pic'], request.form['cover_pic'],
                                         request.form['inputEmail'])

            return render_template('login_page.html', newly_signup=True, signedin=False)
```

5) Now login page welcomes us with a sweet message, we enter our username and password and login_page code in handlers.py works and since select_user returns our user it let us enter the profile page.
![4-3](https://cloud.githubusercontent.com/assets/16434951/19980993/17d055ea-a211-11e6-8985-abe7669651f3.png)

6) In login page we see that we have no cover image, profile image and real name of us on the left side of page. If we want to add this or change our current image addresses or real names we can click the refresh button below frame of profile picture
![5-2](https://cloud.githubusercontent.com/assets/16434951/19980996/1a69fce8-a211-11e6-81e5-5ab9d9e768df.png)

7) After clicking that, a form appears and we can update our informations about images and real name.
![6-2](https://cloud.githubusercontent.com/assets/16434951/19980998/1cf7b7ca-a211-11e6-9294-c9dc94673c81.png)

8) After clicking the change info button the profile_page function in handlers.py works
```python
@site.route('/user_profile/<int:user_id>', methods=['GET', 'POST'])
def user_profile_page(user_id):

    if request.method == 'GET':
        user = UserDatabaseOPS.select_user_with_id(user_id)
        real_name = UserDatabaseOPS.select_user_name_surname(user.username)
        return render_template('user_profile.html', signedin=True, user=user, real_name=real_name)
    else:
        if 'changeImage' in request.form:
            user = UserDatabaseOPS.select_user_with_id(user_id)
            user.profile_pic = request.form['imageURL']
            my_name = request.form['my_name']
            my_surname = request.form['my_surname']
            user.cover_pic = request.form['coverURL']

            user_real_name = UserDatabaseOPS.select_user_name_surname(user.username)

            if user_real_name == -1:
                UserDatabaseOPS.add_real_name(user.username,my_name, my_surname)
            else:
                UserDatabaseOPS.update_real_name(user.username, my_name, my_surname)

            UserDatabaseOPS.update_user(user.username, user.password,
                                        user.profile_pic, user.cover_pic, user.mail_address)

            user_real_name = UserDatabaseOPS.select_user_name_surname(user.username)

        return render_template('user_profile.html', signedin=True, user=user, real_name=user_real_name)
```
In this function our real name and surname is added to users_table if they do not exist, if exists users_name table updated. Also in User table our information is updated by update_user function with new cover and profile image addresses.

9) Our updated page can be seen below.
![8](https://cloud.githubusercontent.com/assets/16434951/19981006/21562efa-a211-11e6-9064-6cf4d730f5ad.png)


10) Also I added some part to provide user to delete its real name from users_table. In the form that we update our information I added a button to delete our real name if it exists in database.
![21](https://cloud.githubusercontent.com/assets/16434951/19970669/bfb70f02-a1ed-11e6-8b24-b9929dbfe832.png)
11) In the form click the red button
![22](https://cloud.githubusercontent.com/assets/16434951/19970675/c3aaed90-a1ed-11e6-9517-74f61ea837e2.png)
12) Voila our real name does not exist anymore
![32](https://cloud.githubusercontent.com/assets/16434951/19970678/c69d8fc6-a1ed-11e6-97da-c306bcb56040.png)
13) I can delete my real name by checking that if delete button is clicked in user_profile_page function in handlers.py. Checking the delete button is added to else section of this function.
```python
@site.route('/user_profile/<int:user_id>', methods=['GET', 'POST'])
def user_profile_page(user_id):

    if request.method == 'GET':
        user = UserDatabaseOPS.select_user_with_id(user_id)
        real_name = UserDatabaseOPS.select_user_name_surname(user.username)
        return render_template('user_profile.html', signedin=True, user=user, real_name=real_name)
    else:
        if 'changeImage' in request.form:
            user = UserDatabaseOPS.select_user_with_id(user_id)
            user.profile_pic = request.form['imageURL']
            my_name = request.form['my_name']
            my_surname = request.form['my_surname']
            user.cover_pic = request.form['coverURL']

            user_real_name = UserDatabaseOPS.select_user_name_surname(user.username)

            if user_real_name == -1:
                UserDatabaseOPS.add_real_name(user.username,my_name, my_surname)
            else:
                UserDatabaseOPS.update_real_name(user.username, my_name, my_surname)

            UserDatabaseOPS.update_user(user.username, user.password,
                                        user.profile_pic, user.cover_pic, user.mail_address)

            user_real_name = UserDatabaseOPS.select_user_name_surname(user.username)

        if 'deleteReal' in request.form:
            user = UserDatabaseOPS.select_user_with_id(user_id)
            UserDatabaseOPS.delete_real_name(user.username)
            user_real_name = UserDatabaseOPS.select_user_name_surname(user.username)

        return render_template('user_profile.html', signedin=True, user=user, real_name=user_real_name)
```
