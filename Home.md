# Frontend Overview

## Project Overview
This repository contains the frontend for the social media app **FOMO**.  
Built with **React**, it renders the UI, manages client‑side state, handles authentication, and sends requests to the backend REST API.

## Tech Stack
- React  
- React Router  
- Axios (or Fetch)  
- JWT Authentication  
- Tailwind CSS / MUI / CSS Modules  
- State Management: Context API or Redux  

## Architecture
- Frontend sends HTTP requests to `/api/v1/...`
- Includes JWT in the `Authorization` header
- Backend returns JSON success/error responses
- UI updates based on response codes and returned data
