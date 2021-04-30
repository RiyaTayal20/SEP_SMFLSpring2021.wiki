# Table of contents
1. [User](#user)
    
    1.1 [Register User](#register)

    1.2 [Login](#login)

    1.3 [Get League by User](#getleaguebyuser)

2. [League](#league)
    
    2.1 [Create League](#createleague)

    2.2 [Join League](#joinleague)

    2.3 [Leave League](#leaveleague)

    2.4 [Disband League](#disbandleague)

    2.5 [Get All Leagues](#getallleagues)

    2.6 [Get All League Names](#getallleaguenames)

    2.7 [Get League by Name](#getleaguebyname)

3. [Trade](#trade)

    3.1 [Make Trade](#maketrade)

<div id='user'/>

# User

<div id='register'/>

**Register User**
----
  Registering a user to the database.

* **URL**

  `/user/register`

* **Method:**

  `POST`
  
*  **URL Params**

     None

* **Data Params**

  `username`: String, user's desired username <br>
  `email`: String, user's email <br>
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
    "username": "username123", <br>
    "email": "email123@gmail.com", <br>
    "password": "password123"
}
```
<div id='login'/>

**Login User**
----
  Authenticates the user and assigns the user a token.

* **URL**

  `/user/login`

* **Method:**

  `POST`
  
*  **URL Params**

     None

* **Data Params**

  `username`: String, username <br>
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

<div id='getleaguebyuser'/>

**Get League by User**
----
  Gets all leagues that a user is a part of. Returns an empty array if there are no leagues found.

* **URL**

  `/user/:username/league`

* **Method:**

  `GET`
  
*  **URL Params**

     `username`: String, username

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {list of League objects} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "League(s) not found" }`

<div id='league'/>

# League

<div id='createleague'/>

**Create League**
----
  Allows an authenticated user to create a league and returns league json object. Initializes an empty portfolio and makes user the league manager by default.

* **URL**

  `/league/create`

* **Method:**

  `POST`

*  **Headers**
   
   Bearer token in authorization header. (Ex: Authorization: 'Bearer ' + token)
  
*  **URL Params**

     None

* **Data Params**
  
  **Required**

  `leagueName`: String, desired league name <br>
  `settings`: Object, object that contains settings params <br>
  `settings.balance`: Number, balance that everyone in the league starts out with <br>
  `settings.endDate`: Date, date at which the league expires and is disbanded <br>
  `settings.maxPlayers`: Number, max players that are allowed in the league

  **Other**

  `leagueKey`: String, specifies a key that is essentially used a password to join a league. defaults to empty string. <br>
  `settings.aiPlayer`: String, number of ai players that will be added to the league. <br>
  `settings.public`: Bool, league visibility; whether a league key is required or not. defaults to false. When this is false, `leagueKey` must be set. <br>
  `settings.commissionPercent`: Number, specifies commission percentage which is deducted as part of a transaction. defaults to 0. <br>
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
<div id='joinleague'/>

**Join League**
----
  Allows an authenticated user to join a league and returns league json object. Initializes an empty portfolio with each new user.

* **URL**

  `/league/join`

* **Method:**

  `POST`

*  **Headers**

    Bearer token in Authorization header. (See above)
  
*  **URL Params**

     None

* **Data Params**
  
  **Required**

  `leagueName`: String, league name <br>
  `leagueKey`: String, associated league key, if applicable, otherwise exclude this param

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ 'Successfully joined league! ({leagueName}) }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : 'Cannot join league that you are already a part of! ({leagueName}) }`

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : 'Cannot join league since it is full! ({leagueName}) }`

* **Sample Call:**
```
{
    "leagueName": "My Awesome League",
    "leagueKey": "secretkey123"
}
```
<div id='leaveleague'/>

**Leave League**
----
  Allows an authenticated user to leave a league and returns league json object. Removes associated portfolio in said league.

* **URL**

  `/league/leave`

* **Method:**

  `POST`

*  **Headers**

    Bearer token in Authorization header. (See above)
  
*  **URL Params**

     None

* **Data Params**
  
  **Required**

  `leagueName`: String, league name

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ 'Successfully left league! ({leagueName}) }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

* **Sample Call:**
```
{
    "leagueName": "My Awesome League",
}
```
<div id='disbandleague'/>

**Disband League**
----
  Allows an authenticated league manager to delete a league entirely and returns a confirmation message.

* **URL**

  `/league/disband`

* **Method:**

  `POST`

*  **Headers**

    Bearer token in Authorization header. (See above)
  
*  **URL Params**

     None

* **Data Params**
  
  **Required**

  `leagueName`: String, league name

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ 'Successfully disbanded league! ({leagueName}) }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`
    
  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ Cannot disband league. User is not the league manager}`

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ Cannot disband league cleanly. Unknown Error occurred. {err}'}`

* **Sample Call:**
```
{
    "leagueName": "My Awesome League",
}
```
<div id='getallleagues'/>

**Get All Leagues**
----
  Get all league objects in the database.

* **URL**

  `/league/find/all`

* **Method:**

  `GET`
  
*  **URL Params**

     None

* **Data Params**
  
     None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {all the leagues} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

<div id='getallleaguenames'/>

**Get League Names**
----
  Get all league names from the database.

* **URL**

  `/league/find/names`

* **Method:**

  `GET`
  
*  **URL Params**

     None

* **Data Params**
  
     None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {all the league names} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

<div id='getleaguebyname'/>

**Get League by Name**
----
  Get a league by specifying a league name. Returns a league object.

* **URL**

  `/league/find/:leagueName`

* **Method:**

  `GET`
  
*  **URL Params**

     `leagueName`: String, league name

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {league object} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

<div id='trade'/>

# Trade

<div id='maketrade'/>

**Make Trade**
----
  Execute a trade in a league of the user's choice. Returns relevant portfolio.

* **URL**

  `/trade/submit`

* **Method:**

  `POST`
  
*  **URL Params**

     None

* **Data Params**

     None
  
   **Required**
  
     `leagueName`: String, league name to perform trade in <br>
     `orderType`: String, type of order to execute. For now, you can specify marketBuy and marketSell. <br>
     `quantity`: Number, quantity of shares to buy <br>
     `tickerSymbol`: String, ticker to specify which share to buy <br>
     `expiryDate`: Date, date and time when the outstanding order should expire

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {portfolio object} }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error: 'Insufficient cash for transaction'}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

* **Sample Call:**
```
{
    "leagueName": "My Awesome League",
    "orderType": "marketBuy",
    "quantity": 1,
    "tickerSymbol": "GME",
    "expiryDate": "2022-04-23T18:25:43"
}
```