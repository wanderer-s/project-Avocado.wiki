**New user sign up**
----

* **URL**

  /users

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   `id = [integer]`<br>


* **Data Params**

  **Required:**

   `loginType = [varchar(50)]`    

* **Success Response:**

  * **Code:** 200 <br>
    **Content:** `{ id : 00000, loginType: "google", username: "codestates", tokenId: 000000}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br>
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br>
    **Content:** `{ error : "You are unauthorized to make this request." }`

---
**User sign out**
----

* **URL**

  /users/signout

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   `id = [integer]`<br>

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK<br>
    **Content:** `{msg : "로그아웃 되었습니다"}
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br>
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br>
    **Content:** `{ error : "You are unauthorized to make this request." }`




