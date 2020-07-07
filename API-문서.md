* 최종!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!! -오원섭

**New user sign up**
----

* **URL**

  /users/signup

* **Method :**

  `POST`
  
*  **URL Params**

   **Required :**
 
   -


* **Data Params**

  **Required :**

   -

* **body**
  
  **Required** :
  `{ userId : <string>, userName: <string>, password: <string>}`

* **Success Response:**

  * **Code:** 200

    **Content :** None
 
* **Error Response:**

  * **Code:** 409

    **Content :** `{ error: "Already exists user" }`


---
User sign in
----


* **URL**

  /users/signin

* **Method :**

  `POST`
  
*  **URL Params**

   **Required :**

   None
* **Data Params**

  None
* **body**
```
{
  loginType : google/facebook/custom, 
  userId : '000000',  (custom일 경우 email을 그대로 입력)
  tokenId : '000000'(social login일때만 입력), 
  password : customId일때만 입력
}
```
* **Success Response :**

  * **Code:** 200 OK

    **Content :** `{ msg : "username님 환영합니다" }`
 
* **Error Response :**

  * **Code :** 404 NOT FOUND

    **Content :** `{ error : "User doesn't exist" }`

  OR

  * **Code :** 401 UNAUTHORIZED

    **Content :** `{ error: "invalid user" }`

---
**User sign out**
----

* **URL**

  /users/signout

* **Method :**

  `POST`
  
*  **URL Params**

   **Required :**
 
   None

* **Data Params**

   None
* **body**
 
   None

* **Success Response :**

  * **Code :** 200 OK

    **Content :** `{ msg : "로그아웃 되었습니다" }
 
* **Error Response :**

  * **Code :** 404 NOT FOUND

    **Content :** `{ error : "User doesn't exist" }`

  OR

  * **Code :** 401 UNAUTHORIZED

    **Content :** `{ error : "You are unauthorized to make this request." }`


---
**words get**
---
* **URL**

  /words

* **Method :**

  `GET`

* **body**

   None

* **Success Response:**

  * **Code :** 200

    **Content :**
```
          { 
            data: [
              { word: { 1: "apple"}, 
                updatedAt: 단어가 수정된 시간,
                sentences: {}
              },
              { word:  {2: "banana"}, 
                updatedAt: 단어가 수정된 시간,
                sentences: {14: "apple is not a banana"}
              }
            ]
          }
```
 
* **Error Response:**
  * **Code :** 401

    **Content :** `{ error: "need user session" }`

---
**Add word**
---
* **URL**

  /words
* **Method :**

  `POST`
* **body**
  
  **Required :**

  `{word = <string>}`

* **Success Response:**

  * **Code:** 200

    **Content :**
```
          { 
            data: [
              { word: { 1: "apple"}, 
                updatedAt: 단어가 수정된 시간,
                sentences: {}
              },
              { word:  {2: "banana"}, 
                updatedAt: 단어가 수정된 시간,
                sentences: {14: "apple is not a banana"}
              }
            ]
          }
```
 
* **Error Response:**

  * **Code:** 401

    **Content :** `{ error: "Invalid user" }`

---
**words edit**
---
* **URL**

  /words

* **Method :**

  `POST`
* **body**
  
  **Required**

    1. 문장추가 : `{ word: {id=<integer>: word=<string>(apple), sentences: [...sentence=<string>](배열) }` 
    2. 단어수정 : `{ word: {id=<integer>: word=<string>, sentences: {...id=<integer>:sentence=<string>}`
    3. 문장수정 : `{ word: {id=<integer>: word=<string>, sentences: {...id=<integer>:sentence=<string>}`
    4. 단어 & 문장 동시수정 :  `{ word: {id=<integer>: word=<string>, sentences: {...id=<integer>:sentence=<string>}`
   
* **Success Response:**

  * **Code:** 200

    **Content:**
```
        { 
            data: [
              { word: { 1: "apple"}, 
                updatedAt: 단어가 수정된 시간,
                sentences: {}
              },
              { word:  {2: "banana"}, 
                updatedAt: 단어가 수정된 시간,
                sentences: {14: "apple is not a banana"}
              }
            ]
          }
```
* **Error Response:**

  * **Code:** 401

    **Content:** `{ error: "Invalid user" }`

---
**words delete**
----
* **URL**
  /words

* **Method :**

* **body**
  
  **Required :**

   1.단어삭제 : `{ wordId : <integer> }` __(관련 문장 같이 삭제)__
   2.문장삭제 : `{ wordId : <integer>, sentenceId: [...<integer>] }`
   
* **Success Response :**

  * **Code :** 200

    **Content :**
```
          { 
            data: [
              { word: { 1: "apple"}, 
                updatedAt: 단어가 수정된 시간,
                sentences: {}
              },
              { word:  {2: "banana"}, 
                updatedAt: 단어가 수정된 시간,
                sentences: {14: "apple is not a banana"}
              }
            ]
          }
```
 
* **Error Response :**

  * **Code :** 401

    **Content :** `{ error : "Invalid user" }`



