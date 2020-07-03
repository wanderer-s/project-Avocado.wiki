**New user sign up**
----

* **URL**

  /users/signup

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   -


* **Data Params**

  **Required:**

   -

* **body**
  
  **Required**
  
  - {'userId' : 'input', 'password' : 'input} 
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:** 
 
* **Error Response:**

  * **Code:** 409 <br>
    **Content:** `Already exists user`


---
**User sign in**
----

* **URL**

  /users/signin

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None
* **Data Params**

  None


* **body**

 `{loginType: 'google/facebook(둘 중 하나만)', userId: '000000',  tokenId: '000000'}`

* **Success Response:**

  * **Code:** 200 OK<br>
    **Content:** `{msg : "로그아웃 되었습니다"}
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br>
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br>
    **Content:** `unvalid user`

---
**User sign out**
----

* **URL**

  /users/signout

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   None

* **Data Params**

  None
* **body**
 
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


---
**words get, post, put, delete**
---



