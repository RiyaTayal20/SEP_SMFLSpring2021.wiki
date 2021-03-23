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

  `{
      "username": String,
      "email": String,
      "password": String
  }`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ {savedUser} }`
 
* **Error Response:**

  * **Code:** 422 UNPROCESSABLE ENTRY <br />
    **Content:** `{ error : "Invalid email/password" }`
