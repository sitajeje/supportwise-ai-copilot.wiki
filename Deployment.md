# Deployment Guide

SupportWise is designed to be deployable on Vercel + Supabase.

---

## 1. Environment Variables
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
GEMINI_API_KEY=

---
 
## 2. Deploying Next.js

On Vercel:

- Connect GitHub repo  
- Add env vars  
- Build  
- Done  

---

## 3. Deploying Supabase

- Enable pgvector  
- Run schema migrations  
- Load seed data  
- Run embedding scripts  

---

## 4. Optional: Docker

Next.js + Supabase CLI can run in Docker for self-hosting.
