# State Management

## Options
- Context API  
- Redux Toolkit  
- Zustand / Recoil  

## What Should Be Stored
- Auth: user, token  
- Global UI state: loading, toasts  
- Caches: feed, messages, notifications  

## Auth Shape Example
auth: {token: string | null, user: { id, email, username, avatarUrl }, status: "idle" | "loading" | "authenticated" | "error"}