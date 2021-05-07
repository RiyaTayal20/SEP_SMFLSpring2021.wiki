# Table of contents
1. [User](#user)
    
    1.1 [Register User](#register)

    1.2 [Login](#login)

    1.3 [Get League by User](#getleaguebyuser)
    
    1.4 [Get all AI Players](#getAI)

2. [League](#league)
    
    2.1 [Create League](#createleague)

    2.2 [Join League](#joinleague)

    2.3 [Leave League](#leaveleague)

    2.4 [Disband League](#disbandleague)
    
    2.5 [Kick Player From League](#kick)
    
    2.6 [Give Money to Player](#donate)

    2.7 [Get All Leagues](#getallleagues)

    2.8 [Get All League Names](#getallleaguenames)

    2.9 [Get League By ID](#getleaguebyID)

    2.10 [Get League by Name](#getleaguebyname)

    2.11 [Get Portfolio](#getPortfolio)

    2.12 [Get Specified Portfolio](#getSpecifiedPortfolio)

    2.13 [Get Curated News](#curatedNews)

    2.14 [Get Summary](#summary)

    2.15 [Get Overview](#overview)

3. [Trade](#trade)

    3.1 [Make Trade](#maketrade)

4. [Tooltips](#tooltips)

    4.1 [Get all Tooltips](#getAllTooltips)

    4.2 [Get Tooltip](#getTooltip)

#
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

* **Sample Call Body:**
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

* **Sample Call Body:**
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

*  **Data Params**

     None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {list of League objects} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "League(s) not found" }`

<div id='getAI'/>

**Get All AI Players**
----
  Gets all AI players in all leagues (required to update AI portfolios)

* **URL**

  `/user/ai`

* **Method:**

  `GET`
  
*  **URL Params**

     None

*  **Data Params**

     None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {list of User objects} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ "League not found" }`

#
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

* **Sample Call Body:**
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

* **Sample Call Body:**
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

* **Sample Call Body:**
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

* **Sample Call Body:**
```
{
    "leagueName": "My Awesome League",
}
```

<div id='kick'/>

**Kick Player from League**
----
  Allows an authenticated league manager to kick a specific player from their league.

* **URL**

  `/league/:league/kick`

* **Method:**

  `POST`

*  **Headers**

    Bearer token in Authorization header. (See above)
  
*  **URL Params**

     `league`: String, league name

* **Data Params**
  
  **Required**

  `username`: String, player to kick

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ Successfully kicked player {username} from {league}! }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ Error: 'League not found'}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ Error: 'Player to Kick not found'}`

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ Cannot kick player. User is not the league manager}`

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ Cannot kick the league manager from league}`

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ Cannot kick player cleanly. Unknown Error occurred. {err}'}`

* **Sample Call:**

`POST /league/MyAwesomeLeague/kick`
```
{
    "username": "jscheire3",
}
```

<div id='donate'/>

**Give Money to Player**
----
  Allows an authenticated league manager to add money to a specific player who is in their league. Money is added directly to the specified user's portfolio as cash

* **URL**

  `/league/:league/donate`

* **Method:**

  `POST`

*  **Headers**

    Bearer token in Authorization header. (See above)
  
*  **URL Params**

     `league`: String, league name

* **Data Params**
  
  **Required**

  `username`: String, player to kick,
  `cash`: Number, amount to add to portfolio

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ Successfully gave $ {cash} to player {username} in {league}! }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ Error: 'League not found'}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ Error: 'Recipient player not found'}`

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ Cannot add money to player. User is not the league manager}`

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ Cannot give money to player cleanly. Unknown Error occurred. {err}'}`

* **Sample Call:**

`POST /league/MyAwesomeLeague/donate`
```
{
    "username": "jscheire3",
    "cash": 100,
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

<div id='getleaguebyID'/>

**Get League By ID**
----
  Get a league by its MongoDB ID

* **URL**

  `/league/findid/:id`

* **Method:**

  `GET`
  
*  **URL Params**

     `id`: String, ID of league

* **Data Params**
  
     None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {League Object} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'Leagues not found'}`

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


<div id='getPortfolio'/>

**Get Portfolio**
----
  Get the portfolio of the authenticated user for the league requested. Returns a portfolio object.

* **URL**

  `/league/portfolio/:league`

* **Method:**

  `GET`
  
*  **URL Params**

     `league`: String, league name

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {Portfolio object} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ {error} }`


<div id='getSpecifiedPortfolio'/>

**Get Specified Portfolio**
----
  Get the portfolio of a user for the league requested. Returns a portfolio object.

* **URL**

  `/league/specifiedportfolio/:league/:username`

* **Method:**

  `GET`
  
*  **URL Params**

     `league`: String, league name,
     `username`: String, player whose portfolio we want

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {Portfolio object} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ {error} }`


<div id='curatedNews'/>

**Get Curated News**
----
  Get a curated news feed based on the user's holdings in a league

* **URL**

  `/league/news/:league/`

* **Method:**

  `GET`
  
*  **URL Params**

     `league`: String, league name,

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {News objects} }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ {error} }`

<div id='summary'/>

**Get Summary**
----
  Get a summary based on the user's holdings in a league for the week and other player's performances.

* **URL**

  `/league/summary/:leagueName/`

* **Method:**

  `GET`
  
*  **URL Params**

     `leagueName`: String, league name,

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    ```
    {
      "startAverage" : (number),
      "endAverage" : (number),
      "leaguePercentageReturn" : (number),
      "leagueDollarReturn" : (number),
      "leaguePercentageReturnDifference" : (number),
      "leagueDollarReturnDifference" : (number),
      "personalStartWorth" : (number),
      "personalEndWorth" : (number),
      "personalPercentageReturn" : (number),
      "personalDollarReturn" : (number),
      "dollarReturnRankings" : (number),
      "percentageReturnRankings" : (number),
      "dollarReturnPlace" : (number),
      "percentageReturnPlace" : (number),
      "SPPercentageReturn" : (number),
      "SPReturnDifference" : (number),
    }
    ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League(s) not found'}`

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ {error} }`

<div id='overview'/>

**Get Overview**
----
  Get a updated prices of all user portfolios within the league. Get list of transactions within the league as well.

* **URL**

  `/league/overview/:leagueName/`

* **Method:**

  `GET`
  
*  **URL Params**

     `leagueName`: String, league name,

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
    ```
    {
      "portfolios" : [ {Portfolio Objects} ],
      "transactions" : [ {Transaction Objects} ],
    }
    ```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ {error} }`

#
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
    **Content:** `{ {Portfolio Object} }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error: 'Insufficient cash for transaction'}`

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error: 'League not found'}`

* **Sample Call Body:**
```
{
    "leagueName": "My Awesome League",
    "orderType": "marketBuy",
    "quantity": 1,
    "tickerSymbol": "GME",
    "expiryDate": "2022-04-23T18:25:43"
}
```

#
<div id='tooltips'/>

# Tooltips

<div id='getAllTooltips'/>

**Get all Tooltips**
----
  Returns all tooltips from the database

* **URL**

  `/tooltips/`

* **Method:**

  `GET`
  
*  **URL Params**

     None

* **Data Params**

     None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {Tooltip Object}, ... }`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Database error" }`

<div id='getTooltip'/>

**Get Tooltip**
----
  Returns all tooltips from the database

* **URL**

  `/tooltips/:term`

* **Method:**

  `GET`
  
*  **URL Params**

     `term`: String, Word to Define

* **Data Params**

     None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {Tooltip Object} }`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Database error" }`