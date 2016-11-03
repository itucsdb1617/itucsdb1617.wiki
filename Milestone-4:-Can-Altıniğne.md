I have added insert, delete, update and select operations for tuples in User Table and tuples in Users Names Table.
Functions for these operations can be found in user.py

Then I added select operation in login page which provides user to log in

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