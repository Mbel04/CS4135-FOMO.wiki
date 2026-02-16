# API Usage (Frontend Guide)

## Base Path
All requests start with:
/api/v1/...
---

# Accounts

### Register/Login
POST `/auth/register`  
POST `/auth/login`  
- Store JWT  
- Update auth state  

### Profile
GET `/users/me`  
PUT `/users/me`

---

# Posts

### Basic
POST `/posts`  
GET `/posts`  
GET `/posts/{postId}`  
DELETE `/posts/{postId}`  

### Likes
POST `/posts/{id}/like`  
DELETE `/posts/{id}/like`

### Saved
POST `/posts/{id}/save`  
DELETE `/posts/{id}/save`  
GET `/users/me/saved-posts`

### Tagging
Send:

{
"content": "Post 1",
"taggedUserIds": ["uuid1", "uuid2"]
}

---

# Categories

GET `/categories`  
POST `/categories` (admin)  
GET `/categories/{id}/posts`  

---

# Stories

POST `/stories`  
GET `/stories`  
DELETE `/stories/{id}`  

---

# Friends System

POST `/friends/requests/{userId}`  
GET `/friends/requests`  
POST `/friends/requests/{requestId}/accept`  
POST `/friends/requests/{requestId}/decline`  
DELETE `/friends/{friendId}`  

Rules:
- No duplicate friend requests  
- Cannot request blocked users  

---

# Blocking & Reports

POST `/blocks/{userId}`  
DELETE `/blocks/{userId}`  
GET `/blocks`  
POST `/reports`

Rules:
- No messaging  
- No friend requests  
- Hide blocked content  

---

# Close Friends

POST `/close-friends/{userId}`  
DELETE `/close-friends/{userId}`  
GET `/close-friends`  

---

# Verified System (Admin)

POST `/admin/users/{userId}/verify`  
POST `/admin/users/{userId}/unverify`  

---

# Messaging

## Direct
POST `/conversations/direct/{userId}`  
GET `/conversations`  
GET `/conversations/{id}/messages`  
POST `/conversations/{id}/messages`  
POST `/conversations/{id}/read`  
GET `/messages/{userId}`  

## Groups
POST `/groupchats`  
GET `/groupchats`  
GET `/groupchats/{id}/messages`  
POST `/groupchats/{id}/messages`  
POST `/groupchats/{id}/members/add/{userId}`  
DELETE `/groupchats/{id}/members/{userId}`  
POST `/groupchats/{id}/leave`  
PUT `/groupchats/{id}`  

---

# Notifications

GET `/notifications`  
POST `/notifications/{id}/read`  
POST `/notifications/read-all`  
DELETE `/notifications/{id}`  
PUT `/notifications/settings`  

---

# Search

GET `/search/users?q={username}`  
GET `/search/posts?q={category}`  

---

# Admin

GET `/admin/reports`  
POST `/admin/reports/{id}/resolve`  
POST `/admin/users/{userId}/ban`  
POST `/admin/users/{userId}/unban`  
DELETE `/admin/users/{userId}`  