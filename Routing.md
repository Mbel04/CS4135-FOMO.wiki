# Routing

## Route Map
- /login
- /register
- /
- /posts/:postId
- /profile
- /messages
- /messages/:conversationId
- /notifications
- /admin

## Auth Guard
- Check JWT before rendering protected routes
- If missing/expired → redirect to /login

## Lazy Loading
Use dynamic imports for pages:\
const FeedPage = React.lazy(() => import("../pages/FeedPage"));