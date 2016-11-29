## Milestone 5: Can Altıniğne

I have 6 tables, 
* USERS and USER_DETAIL tables are connected with USERNAME attribute
* USER_DETAIL and CITIES tables are connected with CITY_ID attribute
* ITEMS and CURRENCIES tables are connected with CURRENCY_NAME attribute of CURRECIES table
* SALES table is connected with ITEMS table with ITEM_ID, connected with CITIES table with CITY_ID and connected with USERS with SELLER_ID

* Add - Delete - Update - Select operations are added for these tables in sales.py, currency.py, city.py and user.py files

* I have changed user detail update and delete section in profile page for this homework. In old times it just update the name but when our detail table come update operations for linked tables (USERS, USER_DETAIL) changed.

* I also create sales page for Knitter and this page contains sales, items, currencies and cities operations.

* My tables are 

```python
# ----------- Can Altinigne - USERS TABLE ----------------------

            query = """CREATE TABLE IF NOT EXISTS USERS (
                                      USER_ID SERIAL PRIMARY KEY,
                                      USERNAME varchar(20) UNIQUE NOT NULL,
                                      USER_PASSWORD varchar(255) NOT NULL,
                                      PROFILE_PIC varchar(255) NOT NULL,
                                      COVER_PIC varchar(255) NOT NULL,
                                      MAIL_ADDRESS varchar(50) NOT NULL,
                                      REGISTER_DATE date NOT NULL
                                    )"""

            # ----------- Can Altinigne - CITIES TABLE ----------------------

            query = """CREATE TABLE IF NOT EXISTS CITIES (
                                                            CITY_ID SERIAL PRIMARY KEY,
                                                            CITY_NAME varchar(50) NOT NULL,
                                                            DISTANCE_TO_CENTER integer NOT NULL,
                                                            COUNTRY varchar(3) NOT NULL
                                                          )"""

            # ----------- Can Altinigne - CURRENCY TABLE ----------------------

            query = """CREATE TABLE IF NOT EXISTS CURRENCIES (
                                                            CURRENCY_NAME varchar(3) PRIMARY KEY UNIQUE NOT NULL,
                                                            CURRENCY_TO_TL numeric(10,2) NOT NULL,
                                                            LAST_UPDATE date
                                                                              )"""

            # ----------- Can Altinigne - ITEMS TABLE ----------------------

            query = """CREATE TABLE IF NOT EXISTS ITEMS (
                                                        ITEM_ID SERIAL PRIMARY KEY UNIQUE NOT NULL,
                                                        ITEM_NAME varchar(50) NOT NULL,
                                                        ITEM_PICTURE varchar(255) NOT NULL,
                                                        ITEM_PRICE numeric(10,2) NOT NULL,
                                                        ITEM_DESCRIPTION text,
                                                        ITEM_CURRENCY varchar(3) REFERENCES CURRENCIES(CURRENCY_NAME)
                                                                      )"""

            # ----------- Can Altinigne - SALES TABLE ----------------------

            query = """CREATE TABLE IF NOT EXISTS SALES (
                                                  SALE_ID SERIAL PRIMARY KEY,
                                                  SELLER_ID INTEGER REFERENCES USERS(USER_ID) ON DELETE CASCADE,
                                                  ITEM_ID INTEGER REFERENCES ITEMS(ITEM_ID) ON DELETE CASCADE,
                                                  CITY_ID INTEGER REFERENCES CITIES(CITY_ID) ON DELETE CASCADE ON UPDATE CASCADE,
                                                  START_DATE date NOT NULL,
                                                  END_DATE date NOT NULL
                                                )"""

            # ----------- Can Altinigne - USER_DETAIL TABLE ----------------------

            query = """CREATE TABLE IF NOT EXISTS USER_DETAIL (
                                                  USERNAME varchar(20) REFERENCES USERS(USERNAME) ON DELETE CASCADE ON UPDATE CASCADE,
                                                  U_NAME varchar(30) NOT NULL,
                                                  U_SURNAME varchar(30) NOT NULL,
                                                  CITY_ID INTEGER REFERENCES CITIES(CITY_ID)
                                                )"""
```

In the profile page when we show out details on page we use select_user_detail function in handlers.py
this function user details and city details which is user_detail table is connected to.

```python
@classmethod
    def select_user_detail(cls, username):
        with dbapi2.connect(database.config) as connection:
            cursor = connection.cursor()

            # ----------- Can Altinigne - USERS TABLE ----------------------

            query = """SELECT USER_DETAIL.*, CITIES.CITY_NAME, CITIES.COUNTRY FROM USER_DETAIL
                       INNER JOIN USERS ON USERS.USERNAME=USER_DETAIL.USERNAME
                       INNER JOIN CITIES ON CITIES.CITY_ID=USER_DETAIL.CITY_ID
                       WHERE USER_DETAIL.USERNAME=%s"""
            user_data = 0

            try:
                cursor.execute(query, (username,))
                user_data = cursor.fetchone()
            except dbapi2.Error:
                connection.rollback()
            else:
                connection.commit()

            cursor.close()

            if user_data and user_data != 0:
                return UserDetails(username=user_data[0], name=user_data[1], surname=user_data[2],
                                   city=user_data[4], country=user_data[5])
            else:
                return -1
```
By gathering this information we can update our details in profile page.

<img width="1680" alt="screen shot 2016-11-29 at 20 14 14" src="https://cloud.githubusercontent.com/assets/16434951/20721394/bba26bd8-b673-11e6-8f3d-4f8af3c8b643.png">

We can select our new city

<img width="1680" alt="screen shot 2016-11-29 at 20 15 42" src="https://cloud.githubusercontent.com/assets/16434951/20721397/bba337e8-b673-11e6-8eaa-061e55ea5096.png">

And our user_detail table have changed with respect to city_id in cities table

<img width="1680" alt="screen shot 2016-11-29 at 20 15 53" src="https://cloud.githubusercontent.com/assets/16434951/20721393/bba24d88-b673-11e6-8b1b-dad678abc75a.png">

In the handlers.py file update_user_detail() works and change user's details and city_id

##In the Knitter Sales page we can add new items by pressing Add new Item button

<img width="1680" alt="screen shot 2016-11-29 at 20 20 38" src="https://cloud.githubusercontent.com/assets/16434951/20721396/bba2911c-b673-11e6-97d4-92b774606029.png">

We enter the item and sale information then the new item is added to item table and then new sale is added to sale table

<img width="1680" alt="screen shot 2016-11-29 at 20 22 05" src="https://cloud.githubusercontent.com/assets/16434951/20721399/bbbdbaf0-b673-11e6-9f24-dbfd28c90b13.png">

Our new item can be seen in middle column
<img width="1680" alt="screen shot 2016-11-29 at 20 22 18" src="https://cloud.githubusercontent.com/assets/16434951/20721400/bbbe72a6-b673-11e6-8ef2-9047cc4450e1.png">

##From right bar we can search items with variety
<img width="1680" alt="screen shot 2016-11-29 at 20 44 08" src="https://cloud.githubusercontent.com/assets/16434951/20721748/f42cea0e-b674-11e6-8860-d9ff6c7da4d2.png">

##First search with a username and gather that user's items
<img width="1680" alt="screen shot 2016-11-29 at 20 44 22" src="https://cloud.githubusercontent.com/assets/16434951/20721752/f45bfb28-b674-11e6-897a-805dac2b3bf9.png">

##We saw his items in middle column
<img width="1680" alt="screen shot 2016-11-29 at 20 44 27" src="https://cloud.githubusercontent.com/assets/16434951/20721749/f45a28d4-b674-11e6-944a-9e99131eaee2.png">

##We can search the closest items
<img width="1680" alt="screen shot 2016-11-29 at 20 44 32" src="https://cloud.githubusercontent.com/assets/16434951/20721750/f45a63f8-b674-11e6-87be-139d4ae42a6a.png">
<img width="1680" alt="screen shot 2016-11-29 at 20 44 38" src="https://cloud.githubusercontent.com/assets/16434951/20721753/f45e76d2-b674-11e6-8597-0a5c618f91bd.png">

##We can search by item's price
<img width="1680" alt="screen shot 2016-11-29 at 20 45 04" src="https://cloud.githubusercontent.com/assets/16434951/20721757/f7266532-b674-11e6-8e9e-2abecb2dc088.png">
<img width="1680" alt="screen shot 2016-11-29 at 20 45 07" src="https://cloud.githubusercontent.com/assets/16434951/20721762/f728e78a-b674-11e6-8ba1-96fe570747a0.png">

##We can search by place
<img width="1680" alt="screen shot 2016-11-29 at 20 45 14" src="https://cloud.githubusercontent.com/assets/16434951/20721761/f7283d1c-b674-11e6-8890-6200a8f3edfb.png">
<img width="1680" alt="screen shot 2016-11-29 at 20 45 18" src="https://cloud.githubusercontent.com/assets/16434951/20721759/f7275460-b674-11e6-9ef9-c253a71b0554.png">

##And we can search the closest items to us (use distance_to_center)
<img width="1680" alt="screen shot 2016-11-29 at 20 45 24" src="https://cloud.githubusercontent.com/assets/16434951/20721760/f7277882-b674-11e6-88bb-ccc342af22bb.png">

##We can delete our items also
<img width="1680" alt="screen shot 2016-11-29 at 20 52 47" src="https://cloud.githubusercontent.com/assets/16434951/20721956/d5dd5cf4-b675-11e6-84fd-e18059187ba4.png">
<img width="1680" alt="screen shot 2016-11-29 at 20 52 51" src="https://cloud.githubusercontent.com/assets/16434951/20721957/d5dff180-b675-11e6-873a-52cd8bffafea.png">

##In functions in sales.py file these queries work for search operations
```python
query = """SELECT s.SALE_ID, u.USERNAME, u.PROFILE_PIC, u.MAIL_ADDRESS, s.START_DATE, s.END_DATE, i.*, CITIES.CITY_NAME, CITIES.COUNTRY
                       FROM USERS AS u
                       INNER JOIN SALES AS s ON s.SELLER_ID=u.USER_ID
                       INNER JOIN ITEMS AS i ON s.ITEM_ID=i.ITEM_ID
                       INNER JOIN CURRENCIES AS c ON i.ITEM_CURRENCY=c.CURRENCY_NAME
                       INNER JOIN CITIES ON s.CITY_ID=CITIES.CITY_ID
                       WHERE u.USERNAME=%s"""

            query = """SELECT s.SALE_ID, u.USERNAME, u.PROFILE_PIC, u.MAIL_ADDRESS, s.START_DATE, s.END_DATE, i.*, CITIES.CITY_NAME, CITIES.COUNTRY FROM USERS AS u
                           INNER JOIN SALES AS s ON s.SELLER_ID=u.USER_ID
                           INNER JOIN ITEMS AS i ON s.ITEM_ID=i.ITEM_ID
                           INNER JOIN CURRENCIES AS c ON i.ITEM_CURRENCY=c.CURRENCY_NAME
                           INNER JOIN CITIES ON s.CITY_ID=CITIES.CITY_ID
                           WHERE u.USERNAME<>%s
                           ORDER BY current_date-s.START_DATE
                           LIMIT 10"""

            query = """SELECT s.SALE_ID, u.USERNAME, u.PROFILE_PIC, u.MAIL_ADDRESS, s.START_DATE, s.END_DATE, i.*, CITIES.CITY_NAME, CITIES.COUNTRY FROM USERS AS u
                               INNER JOIN SALES AS s ON s.SELLER_ID=u.USER_ID
                               INNER JOIN ITEMS AS i ON s.ITEM_ID=i.ITEM_ID
                               INNER JOIN CURRENCIES AS c ON i.ITEM_CURRENCY=c.CURRENCY_NAME
                               INNER JOIN CITIES ON s.CITY_ID=CITIES.CITY_ID
                               WHERE c.CURRENCIES=%s AND u.USERNAME<>%s
                               """

            query = """SELECT s.SALE_ID, u.USERNAME, u.PROFILE_PIC, u.MAIL_ADDRESS, s.START_DATE, s.END_DATE, i.*, CITIES.CITY_NAME, CITIES.COUNTRY FROM USERS AS u
                                   INNER JOIN SALES AS s ON s.SELLER_ID=u.USER_ID
                                   INNER JOIN ITEMS AS i ON s.ITEM_ID=i.ITEM_ID
                                   INNER JOIN CURRENCIES AS c ON i.ITEM_CURRENCY=c.CURRENCY_NAME
                                   INNER JOIN CITIES ON s.CITY_ID=CITIES.CITY_ID
                                   WHERE CITIES.CITY_ID=%s
                                   """

            query = """SELECT s.SALE_ID, u.USERNAME, u.PROFILE_PIC, u.MAIL_ADDRESS, s.START_DATE, s.END_DATE, i.*, CITIES.CITY_NAME, CITIES.COUNTRY FROM USERS AS u
                                       INNER JOIN SALES AS s ON s.SELLER_ID=u.USER_ID
                                       INNER JOIN ITEMS AS i ON s.ITEM_ID=i.ITEM_ID
                                       INNER JOIN CURRENCIES AS c ON i.ITEM_CURRENCY=c.CURRENCY_NAME
                                       INNER JOIN CITIES ON s.CITY_ID=CITIES.CITY_ID
                                       WHERE u.USERNAME<>%s
                                       ORDER BY
                                       abs((SELECT DISTANCE_TO_CENTER FROM CITIES WHERE CITY_ID=%s)- CITIES.DISTANCE_TO_CENTER)
                                       LIMIT 10
                                       """

            query = """SELECT s.SALE_ID, u.USERNAME, u.PROFILE_PIC, u.MAIL_ADDRESS, s.START_DATE, s.END_DATE, i.*, CITIES.CITY_NAME, CITIES.COUNTRY FROM USERS AS u
                                           INNER JOIN SALES AS s ON s.SELLER_ID=u.USER_ID
                                           INNER JOIN ITEMS AS i ON s.ITEM_ID=i.ITEM_ID
                                           INNER JOIN CURRENCIES AS c ON i.ITEM_CURRENCY=c.CURRENCY_NAME
                                           INNER JOIN CITIES ON s.CITY_ID=CITIES.CITY_ID
                                           WHERE u.USERNAME<>%s
                                           AND i.ITEM_PRICE * c.CURRENCY_TO_TL < %s * (SELECT CURRENCY_TO_TL FROM CURRENCIES WHERE CURRENCY_NAME=%s)
                                           """

```

##In HTML files there are hidden inputs that keeps city_id, item_id, sale_id, currency_id. These inputs are sent to handlers.py file and in handlers.py file with respect to these values, the operations are made. These input values can change when the select option changes, an example is shown below

```HTML

<div class="form-group">
                            <label for="city_select">Select a new city</label>
                            <select class="form-control" id="city_select" name="city" required>
                                {% for city in cities %}
                                    {% if city.name == real_name.city and city.country == real_name.country %}
                                        <option selected
                                                value="{{ city.id }}">{{ city.name }}, {{ city.country }}</option>
                                    {% else %}
                                        <option value="{{ city.id }}">{{ city.name }}, {{ city.country }}</option>
                                    {% endif %}
                                {% endfor %}

                            </select>
                        </div>

                        <div class="form-group">
                            <div class="input-group">
                                <input type="hidden" name="city_id" class="form-control" value="{{ my_city.id }}" id="city_id"/>
                            </div>
                        </div>

```

```javascript
 $('#city_select').on('change', function () {
            var selection = $(this).val();
            $('#city_id').val(selection);
        });
```

## The values change by Javascript command when the select option changes. These type can be seen in knitter sales, user profile and sign up page

## Also in the new sign up page both attributes from user and user_detail table is gathered and added to these tables
<img width="1680" alt="screen shot 2016-11-29 at 21 17 47" src="https://cloud.githubusercontent.com/assets/16434951/20722879/56306394-b679-11e6-9aa9-817a37e06045.png">