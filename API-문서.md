* 원본은 백업해 두었습니다. 혹시 필요해지시면 말씀해주세요 -권덕주-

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

 `{loginType: 'google/facebook/custom', userId: '000000',  tokenId: '000000(social login일때만 입력', password: "customId일때만 입력" }`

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
**words get**
---
* **URL**

/words

* **body**
  
  **Required**
    None
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': [{'word': 'apple', 'sentences': ['apple is an apple', 'apple is not a banana']}]}`
 
* **Error Response:**

  * **Code:** 401 <br>
    **Content:** `need user session`

---
**words post**
---
* **URL**

/words

* **body**
  
  **Required**
    `{word: 'apple', sentences:['apple is an apple','apple is not a banana']}`
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': [{word: 'apple', sentences: ['apple is an apple', 'apple is not a banana']}]}`
 
* **Error Response:**


  * **Code:** 401 <br>
    **Content:** `invaild user`

---
**words put**
---
* **URL**

/words
* **body**
  
  **Required**
    `{word: “apple”, sentences:['is apple pineapple?','no'] , wordId:0}` 
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': [{'word': 'apple', 'sentences': ['is apple pineapple?', 'no']}]}`
 
* **Error Response:**

  * **Code:** 401 <br>
    **Content:** `unvalid user`

---
**words delete**
---
* **URL**

/words
* **body**
  
  **Required**
    `{'wordId' : 0}`
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': []`
 
* **Error Response:**

  * **Code:** 401 <br>
    **Content:** `invalid user`



