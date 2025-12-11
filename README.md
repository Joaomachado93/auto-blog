# Auto-Blog – Full-Stack Technical Challenge

This project was developed as part of the Assimetria full-stack technical challenge.  
It implements a fully containerized, auto-generated blog platform using:

- **React + Vite** (frontend)
- **Node.js + Express** (backend)
- **PostgreSQL or fallback JSON storage**
- **Docker**
- **AWS EC2 + ECR + CodeBuild**
- **Daily automatic article generation**

---

## Features

### **Frontend**
- Displays a list of blog articles
- Allows opening an article to view full content
- Lightweight UI built with **React + Vite**
- Communicates with backend via `VITE_API_URL`

### **Backend**
- Endpoints:
  - `GET /articles` — list all articles  
  - `GET /articles/:id` — get a single article  
  - `POST /articles/generate-now` — manually generate a new article
- Contains a **daily cron job** that generates 1 new article every day
- AI-powered article generation *with full fallback*:
  - Uses OpenAI **only if an API key is available**
  - Always returns a valid article (never crashes due to missing credits)
  - Zero cost unless user intentionally adds an API key

---

## AI Text Generation

The backend supports 3 modes automatically:

1. **OpenAI generation**  
   - Used only if `OPENAI_API_KEY` is provided  
   - Fully wrapped in `try/catch` to guarantee no runtime failures  

2. **Fallback AI article**  
   - Automatically used when:
     - No API key exists
     - Quota is exceeded
     - Any API error occurs  

3. **Cron fallback demo article**  
   - Ensures daily article generation always succeeds

---

## Docker Setup

### **Local Development**
```sh
cd infra
docker compose up --build
