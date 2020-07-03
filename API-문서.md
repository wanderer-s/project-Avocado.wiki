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
    - `{'userId': 'test, 'userName: 'test', 'data': {'apple': ['apple is an apple', 'apple is not a banana']}}`
 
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
    `{'word' : 'apple'}`
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': {'apple': ['apple is an apple', 'apple is not a banana']}}`
 
* **Error Response:**

  * **Code:** 400 <br>
    **Content** `words already exists`
  
   OR

  * **Code:** 401 <br>
    **Content:** `unvaild user`

---
**words put**
---
* **URL**

/words
* **body**
  
  **Required**
    `{'originalWord' : 'apple', 'editWord' : 'banana'}`  -> 실제로는 word의 id를 통해서 순서나 구별이 가능할듯
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': {'banana': ['apple is an apple', 'apple is not a banana']}}`
 
* **Error Response:**

  * **Code:** 400 <br>
    **Content** `already exists banana`(이미 수정할 단어가 데이터베이스에 존재할 경우) or  `no exists apple` (원래 단어가 없을 경우)
 
   OR

  * **Code:** 401 <br>
    **Content:** `unvalid user`

---
**words delete**
---
* **URL**

/words
* **body**
  
  **Required**
    `{'word' : 'banana'}`
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': {}`
 
* **Error Response:**

  * **Code:** 401 <br>
    **Content:** `unvalid user`

---
**sentence post**
---
* **URL**

/words/sentences

* **body**
  
  **Required**
    `{'word' : 'apple', 'sentence' : 'apple1'}`
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': {'apple': ['apple is an apple', 'apple is not a banana']}}`
 
* **Error Response:**

  * **Code:** 401 <br>
    **Content** `invalid user`


---
**sentence put**
---
* **URL**

/words/sentences
* **body**
  
  **Required**
    `{'word': 'apple' 'originalSentence' : 'apple1', 'editSentence' : 'apple1'}`  -> 실제로는 sentence id를 통해서 순서나 구별이 가능할듯
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': {'banana': ['apple is an apple', 'apple is not a banana']}}`
 
* **Error Response:**

  * **Code:** 400 <br>
    **Content** `already exists apple1`(이미 수정할 문장이 데이터베이스에 존재할 경우) or  `no exists apple1` (원래 문장이 없을 경우) 
 
   OR

  * **Code:** 401 <br>
    **Content:** `invalid user`

---
**sentence delete**
---
* **URL**

/words
* **body**
  
  **Required**
    `{'word' : 'banana', 'sentence': 'banana1'}`
   

* **Success Response:**

  * **Code:** 200 <br>
    **Content:**
    - `{'userId': 'test, 'userName: 'test', 'data': {}}`
 
* **Error Response:**

  * **Code:** 401 <br>
    **Content:** `invalid user`




