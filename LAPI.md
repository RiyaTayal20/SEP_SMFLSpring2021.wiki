# User

**Register User**
----
  Registering a user to the database.

* **URL**

  /user/register

* **Method:**

  `POST`
  
*  **URL Params**

     None

* **Data Params**

  `username`: String, user's desired username
  `email`: String, user's email
  `password`: String, user's desired password

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {savedUser} }`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Invalid email/password" }`

* **Sample Call:**
```
{
    "username": "username123",
    "email": "email123@gmail.com",
    "password": "password123"
}
```

**Login User**
----
  Authenticates the user and assigns the user a token.

* **URL**

  /user/login

* **Method:**

  `POST`
  
*  **URL Params**

     None

* **Data Params**

  `username`: String, username
  `password`: String, password

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {token} }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Incorrect username/password" }`

* **Sample Call:**
```
{
    "username": "username123",
    "password": "password123"
}
```

# League

**Create League**
----
  Allows an authenticated user to create a league and returns league json object. Initializes an empty portfolio and makes user the league manager by default.

* **URL**

  /league/create

* **Method:**

  `POST`
  
*  **URL Params**

     None

* **Data Params**
  
  **Required**

  `leagueName`: String, desired league name
  `settings`: Object, object that contains settings params
  `settings.balance`: Number, balance that everyone in the league starts out with
  `settings.endDate`: Date, date at which the league expires and is disbanded
  `settings.maxPlayers`: Number, max players that are allowed in the league

  **Other**

  `leagueKey`: String, specifies a key that is essentially used a password to join a league. defaults to empty string.
  `settings.aiPlayer`: String, number of ai players that will be added to the league.
  `settings.public`: Bool, league visibility; whether a league key is required or not. defaults to false. When this is false, `leagueKey` must be set.
  `settings.commissionPercent`: Number, specifies commission percentage which is deducted as part of a transaction. defaults to 0.
  `settings.tradeLimit`: Number, number of trades allowed within a trading day. defaults to 0.


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {savedLeague} }`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Incorrect params" }`

* **Sample Call:**
```
{
    "leagueName": "My Awesome League",
    "leagueKey": "secretkey123",
    "settings": {
        "balance": 500,
        "aiPlayer": 0,
        "endDate": "2022-04-23T18:25:43",
        "maxPlayers": 5,
    }
}
```