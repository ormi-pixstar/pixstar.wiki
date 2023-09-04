## API 명세

## 1. User
### 1.1 회원가입

- URL: 'POST' /users/signin/
- Request
    
    ```json
    {
        "username" : String,
        "email" : String,
        "password" : String,
        "confirm_password" : String
    }
    ```
    
- Respon
    - Success
        
        ```json
        { 
            "status" : 201,
            "message" : "Signup is successful"
        }
        ```
        
    - Fail
        
        ```json
        # 가입하려는 이메일 존재
        { 
            "status" : 400, 
            "email": ["user의 email은/는 이미 존재합니다."]
        }
        ```
        

---

### 1.2 로그인

- Description:
- URL: `POST`  /users/login/
- Request
    
    ```json
    {
        "email" : String,
        "password" : String
    }
    ```
    
- Response
    - Success
        
        ```json
        {
            "status" : 201,
            "message": "로그인 완료",
            "user": {
                "id": Int,
                "username": String
            }
        }
        ```
        
    - Fail
        
        ```json
        # 이메일 또는 비밀번호 불일치
        {
            "status" : 400, 
            "detail": [
                "이메일, 비밀번호를 확인해 주세요."
            ]
        }
        ```
        

---

### 1.3 로그아웃

- Description:
- URL: `POST`/users/logout/
- Response
    - Success
        
        ```json
        {
            "status" : 200,
            "message": "Successfully logged out"
        }
        ```
        

---

### 1.4 회원탈퇴

- Description:
- URL: `POST` /users/signout/
- Response
    - Success
        
        ```json
        {
            "status" : 200,
            "message": "회원 탈퇴"
        }
        ```
        

---

## 2. Profile
### 2.1 프로필 조회

- Description:
- URL: `GET` /user/profile/{user_id}/
- Response
    - Success
        
        ```json
        {
            "status" : 200,
            "user" : {
                "id": 1,
                "email": "test@email.com",
                "username": "test",
                "image_url": null
            }
        }
        ```
        

---

### 2.2 프로필 수정

- Description:
- URL: `PUT` /user/profile/update/
- Request
    
    ```json
    {
        "confirm_password" : String,
        "username" : String,
        "email" : String,
        "password" : String
    }
    ```
    
- Response
    - Success
        
        ```json
        {
            "status" : 200,
            "message": "프로필 수정 완료"
        }
        ```
        
    - Fail
        
        ```json
        # 현재 비밀번호 불일치
        {
    	    "status" : 400,
    	    "password": [
    	        "비밀번호가 올바르지 않습니다."
    	    ]
        }
        ```
        

---

## 3. Post
### 3.1 게시글 작성

- Description:
- URL: `POST` /user/profile/update/
- Request
    
    ```json
    {
    	"content" : String,
    	"image_url" : String,
    }
    ```
    
- Response
    - Success
        
        ```json
        {
    	    "status" : 201,
        }
        ```
        
    - Fail
        
        ```json
        {
            "status" : 400,
        }
        ```
        

---

### 3.2 게시글 목록 조회

- Description:
- URL: `GET` /post/list/
- Response
    - Success
        
        ```json
        {
    	    "status" : 200,
    	    "results": [
            {
                "id": Int,
                "writer": {
                    "id": Int,
                    "email": String,
                    "username": String,
                    "image_url": String
                },
                "image_urls": String,
                "content": String,
                "created_at": Date,
                "updated_at": Date,
                "like": []
            }, ...
    	    ],
    	    "count": Int,
    	    "next": String,
    	    "previous": String
        }
        ```
        

---

### 3.3 게시글 상세 페이지 조회

- Description:
- URL: `GET` /post/detail/{id}/
- Response
    - Success
        
        ```json
        {
            "status" : 200,
            {
                "id": Int,
                "writer": {
                    "id": Int,
                    "email": String,
                    "username": String,
                    "image_url": String
                },
                "image_urls": String,
                "content": String,
                "created_at": Date,
                "updated_at": Date,
                "like": []
            }
        }
        ```
        
    - Fail
        
        ```json
        {
            "status" : 400,
        }
        ```
        

---

### 3.4 게시글 상세 페이지 수정

- Description:
- URL: `PUT` /post/detail/{id}/
- Request
    
    ```json
    {
    	"content" : String,
    	"image_url" : String,
    }
    ```
    
- Response
    - Success
        
        ```json
        {
            "status" : 201,
        }
        ```
        
    - Fail
        
        ```json
        {
    	    "status" : 400,
        }
        ```
        

---

### 3.5 게시글 상세 페이지 삭제

- Description:
- URL: `DELETE` /post/detail/{id}/delete/
- Response
    - Success
        
        ```json
        {
            "status" : 204,
        }
        ```
        
    - Fail
        
        ```json
        {
            "status" : 400,
        }
        ```
        

---

### 3.6 게시글 검색 및 정렬

- Description:
- URL:
    - 최신순
    `GET` /list?search=검색어&sort=desc/
    - 인기순
    `GET` /list?search=검색어&sort=likes/   
- Response
    - Success
        
        ```json
        {
           "status" : 200,
        }
        ```
        
    - Fail
        
        ```json
        {
            "status" : 400,
        }
        ```
        

---

### 3.7 게시글 좋아요

- Description:
- URL: `PUT` /post/detail/{id}/like/
- Response
    - Success
        
        ```json
        {
            "status" : 200,
        }
        ```
        
    - Fail
        
        ```json
        {
            "status" : 400,
        }
        ```
        

---

## 4. Comment
### 4.1 댓글 생성

- Description:
- URL: `POST` /post/detail/{post_id}/comment/
- Request
    
    ```json
    {
        "comment" : String
    }
    ```
    
- Response
    - Success
        
        ```json
        {
            "status" : 201,
            {
                "post": Int,
                "id": Int,
                "writer" : User,
                "parent": Int,
                "comment": String,
                "created_at": Date,
                "updated_at": Date,
                "reply": []
            }
        }
        ```
        
    - Fail
        
        ```json
        {
            "status" : 400,
        }
        ```
        

---

### 4.2 대댓글 생성

- Description:
- URL: `POST` /post/detail/{post_id}/comment/{comment_id}/
- Request
    
    ```json
    {
        "comment" : String
    }
    ```
    
- Response
    - Success
        
        ```json
        {
            "status" : 201,
            {
                "post": Int,
                "id": Int,
                "writer" : User,
                "parent": Int,
                "comment": String,
                "created_at": Date,
                "updated_at": Date,
                "reply": []
            }
        }
        ```
        
    - Fail
        
        ```json
        {
            "status" : 400,
        }
        ```
        

---

### 4.3 댓글 조회

- Description:
- URL: `GET` /post/detail/{post_id}/comment/
- Response
    - Success
        
        ```json
        {
            "status" : 200,
            {
                "post": Int,
                "id": Int,
                "writer" : User,
                "parent": Int,
                "comment": String,
                "created_at": Date,
                "updated_at": Date,
                "reply": []
            }
        }
        ```
        
    - Fail
         
        ```json
        {
            "status" : 400,
        }
        ```
        

---

### 4.4 댓글 수정

- Description:
- URL: `PUT` /post/detail/{post_id}/comment/{comment_id}/
- Request
    
    ```json
    {
        "comment" : String
    }
    ```
    
- Response
    - Success
        
        ```json
        {
            "status" : 200,
            {
                "post": Int,
                "id": Int,
                "writer" : User,
                "parent": Int,
                "comment": String,
                "created_at": Date,
                "updated_at": Date,
                "reply": []
            }
        }
        ```
        
    - Fail
        
        ```json
        {
            "status" : 400,
        }
        ```
        

---

### 4.5 댓글 삭제

- Description:
- URL: `DELETE` /post/detail/{post_id}/comment/{comment_id}/
- Response
    - Success
        
        ```json
        {
            "status" : 204,
            "message" : "삭제되었습니다."
        }
        ```
        
    - Fail
        
        ```json
        {
            "status" : 400,
        }
        ```
        

---