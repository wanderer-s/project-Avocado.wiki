* 누락된 부분을 추가하고 전체적으로 정리하는 차원으로 API문서 수정하였습니다 -오원섭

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
          { userId: "test",
            userName: "test",
            data: [
              { word: "apple",
                sentences: [
                       "apple is an apple",
                       "apple is not a banana"
                ]
              }
            ]
          }
```
 
* **Error Response:**
  * **Code :** 401

    **Content :** `{ error: "need user session" }`

---
**words post**
---
* **URL**

  /words
* **Method :**

  `POST`
* **body**
  
  **Required :**

  `{ word: <string>, sentences: <string, string> }`

* **Success Response:**

  * **Code:** 200

    **Content :**
```
         { userId: "test",
           userName: "test",
           data: [
            { word: "apple",
              sentences: [
                  "apple is an apple",
                  "apple is not a banana"
              ]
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

   `{ word: <string>, sentences:[<string>, <string>], wordId: <integer> }` 
   
* **Success Response:**

  * **Code:** 200

    **Content:**
```
         { userId: "test",
           userName: "test",
           data: [
            { word: "apple",
              sentences: [
                 "is apple pineapple?",
                 "no"
               ]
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

   `{ wordId : <integer> }`
   

* **Success Response :**

  * **Code :** 200

    **Content :**
```
          { userId: "test",
            userName: "test",
            data: []
          }
```
 
* **Error Response :**

  * **Code :** 401

    **Content :** `{ error : "Invalid user" }`



