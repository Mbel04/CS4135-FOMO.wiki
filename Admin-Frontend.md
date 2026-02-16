# Admin (Frontend)

## Purpose
Admin users manage reports & bans.

## Endpoints
- GET /admin/reports
- POST /admin/reports/{id}/resolve
- POST /admin/users/{userId}/ban
- POST /admin/users/{userId}/unban
- DELETE /admin/users/{userId}

## Rules
- Only admins see admin pages
- Admin UI hidden for normal users