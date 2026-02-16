# Axios Client & API Layer

## Axios Instance
import axios from "axios";\
const api = axios.create({baseURL: import.meta.env.VITE_API_BASE_URL ||\
process.env.REACT_APP_API_BASE_URL,});\
api.interceptors.request.use((config) => {const token = localStorage.getItem("jwt");if (token)\ 
config.headers.Authorization = Bearer ${token}; return config;});\
export default api;\

## Example Auth Service

import api from "./http";\
export const login = (data) => api.post("/auth/login", data);export const register = (data) =>\ 
api.post("/auth/register", data);export const getMe = () => api.get("/users/me");export const updateMe =\
(data) => api.put("/users/me", data);\

## Example Posts Service

import api from "./http";\
export const getFeed = () => api.get("/posts");export const createPost = (data) => api.post("/posts", data);\
export const getPost = (id) => api.get(/posts/${id});\