# JWT (Frontend Auth)

## Purpose
JWT authenticates the user without server sessions.  
Frontend stores token after login and includes:
## Authorization: Bearer
## Login Flow
1. User submits email/username + password  
2. Backend validates  
3. Backend returns JWT  
4. Frontend stores token  
5. All protected requests include token  

## Protected Endpoints
Frontend must:
- attach JWT on protected requests
- on **401 Unauthorized** → log out + redirect to login  
- on **403 Forbidden** → show “Access Denied”

## Token Expiry
Expired tokens return:
## 401 Unauthorized
Frontend should:
- clear token
- redirect to login
- show “Session expired”

## Status Codes (Frontend Meaning)
- 200 → OK  
- 201 → Created  
- 400 → Bad input  
- 401 → Not logged in  
- 403 → Not allowed  
- 404 → Not found  