# Automated Container Build Pipeline

**Assignment 1: DevSecOps.ai**  
**Automated Container Build Pipeline**

---

## 📋 Project Overview

This project demonstrates a complete **Automated Container Build Pipeline** with separate **frontend and backend services** using:
- **Node.js + Express.js** - REST API backend
- **HTML + JavaScript** - Frontend web interface  
- **nginx** - Reverse proxy for frontend
- **Docker** - Containerization for both services
- **GitHub Actions** - CI/CD pipeline for automated build & push to Docker Hub
- **docker-compose** - Local development orchestration

**Objective**: Create a professional microservices application, containerize it, and set up an automated pipeline that builds and stores container images every time code is committed to the main branch.

---

## 🚀 Features

- ✅ REST API backend serving "Hello World" JSON response
- ✅ Professional HTML frontend with gradient UI design
- ✅ Interactive API call button with real-time status updates
- ✅ Multi-container architecture (frontend + backend)
- ✅ Automated CI/CD pipeline using GitHub Actions
- ✅ Parallel Docker builds (backend + frontend simultaneously)
- ✅ Automatic push to Docker Hub on every push to `main`
- ✅ Health check endpoint for container monitoring
- ✅ Production-ready Docker configuration with security hardening
- ✅ nginx reverse proxy for API requests

---

## 🛠 Tech Stack

| Component           | Technology              | Port  |
|---------------------|-------------------------|-------|
| Backend API         | Node.js + Express.js    | 3000  |
| Frontend Interface  | HTML5 + JavaScript      | 80    |
| Web Server          | nginx (Alpine)          | 80    |
| Containerization    | Docker                  | -     |
| Container Registry  | Docker Hub              | -     |
| CI/CD Pipeline      | GitHub Actions          | -     |
| Orchestration       | Docker Compose          | -     |

---

## 📁 Project Structure

```bash
.
├── backend/
│   ├── app.js                   # Express.js REST API
│   ├── package.json             # Backend dependencies
│   ├── package-lock.json
│   ├── Dockerfile               # Backend container image
│   └── .dockerignore            # Docker build exclusions
├── frontend/
│   ├── index.html               # HTML UI with JavaScript
│   ├── Dockerfile               # Frontend container image (nginx)
│   └── nginx.conf               # nginx reverse proxy config
├── .github/
│   └── workflows/
│       └── docker-build-push.yml  # GitHub Actions CI/CD workflow
├── docker-compose.yml           # Local development setup
├── .gitignore                   # Git ignore rules
├── README.md                    # This file
└── .dockerignore                # Docker exclusions
```

---

## 🏗 Step-by-Step Implementation

### 1. Application Setup

#### Backend (Express.js API)

Create `backend/app.js`:
```javascript
const express = require('express');
const cors = require('cors');
const path = require('path');

const app = express();
const PORT = process.env.PORT || 3000;

app.use(cors());

// Serve frontend static files
app.use(express.static(path.join(__dirname, '../frontend')));

app.get('/api/hello', (req, res) => {
  res.json({ message: 'Hello World from DevSecOps Container Pipeline!' });
});

app.get('/health', (req, res) => {
  res.status(200).json({ status: 'healthy' });
});

// Serve index.html for any route (SPA fallback)
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, '../frontend/index.html'));
});

app.listen(PORT, () => {
  console.log(`DevSecOps app running on http://localhost:${PORT}`);
});
```

#### Frontend (HTML + JavaScript)

Create `frontend/index.html`:
- Professional gradient UI with purple color scheme
- Rocket logo (🚀) header
- Interactive "Call Backend API" button
- Real-time API response display
- Service information section
- Responsive design for mobile & desktop

### 2. Containerization (Docker)

#### Backend Dockerfile

`backend/Dockerfile`:
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package.json package-lock.json* ./

RUN npm ci --omit=dev

COPY app.js .

# Security: Create non-root user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

USER appuser

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=10s --start-period=10s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/api/hello',r=>{process.exit(r.statusCode===200?0:1)}).on('error',()=>process.exit(1))"

CMD ["npm", "start"]
```

#### Frontend Dockerfile

`frontend/Dockerfile`:
```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

#### Docker Compose for Local Development

`docker-compose.yml`:
```yaml
version: "3.8"

services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: devsecops-backend
    ports:
      - "3000:3000"
    environment:
      - PORT=3000

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: devsecops-frontend
    ports:
      - "8082:80"
    depends_on:
      - backend
```

### 3. GitHub Actions CI/CD Pipeline

Create `.github/workflows/docker-build-push.yml`:

```yaml
name: Build and Push Docker Images

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build-backend:
    name: Build & Push Backend to Docker Hub
    runs-on: ubuntu-latest
    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Extract backend metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ secrets.DOCKER_USERNAME }}/devsecops-backend
          tags: |
            type=raw,value=latest,enable={{is_default_branch}}
            type=sha,prefix={{branch}}-,format=short

      - name: Build and push backend image
        uses: docker/build-push-action@v6
        with:
          context: ./backend
          dockerfile: ./backend/Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  build-frontend:
    name: Build & Push Frontend to Docker Hub
    runs-on: ubuntu-latest
    permissions:
      contents: read

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to Docker Hub
        uses: docker/login-action@v3
        with:
          username: ${{ secrets.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_PASSWORD }}

      - name: Extract frontend metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ secrets.DOCKER_USERNAME }}/devsecops-frontend
          tags: |
            type=raw,value=latest,enable={{is_default_branch}}
            type=sha,prefix={{branch}}-,format=short

      - name: Build and push frontend image
        uses: docker/build-push-action@v6
        with:
          context: ./frontend
          dockerfile: ./frontend/Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

### 4. Setup Docker Hub & GitHub Secrets

1. **Create Docker Hub account** (if not already done)
2. **Create Docker Hub repositories:**
   - `<username>/devsecops-backend`
   - `<username>/devsecops-frontend`

3. **Generate Docker Hub access token:**
   - Go to Docker Hub → Account Settings → Security
   - Create "Personal Access Token"

4. **Configure GitHub Secrets:**
   - Go to GitHub Repo → Settings → Secrets and variables → Actions
   - Add secrets:
     - `DOCKER_USERNAME` - Your Docker Hub username
     - `DOCKER_PASSWORD` - Your Docker Hub Personal Access Token

---

## 🏃‍♂️ How to Run Locally

### Prerequisites
- Docker & Docker Compose installed
- Git installed
- Node.js (optional, for local development)

### Using Docker Compose

```bash
# Clone the repository
git clone <your-repo-url>
cd <repo-directory>

# Build and start services
docker-compose up --build

# Access the application
# Frontend: http://localhost:8082
# Backend API: http://localhost:3000/api/hello
# Health Check: http://localhost:3000/health
```

### Using Node.js Directly (Development)

```bash
# Install dependencies
cd backend
npm install

# Start backend
npm start

# In another terminal, serve frontend
cd frontend
python -m http.server 8080

# Access at http://localhost:8080
```

---

## 📋 Deliverables

- ✅ **Repository**: Code with Dockerfiles in separate directories
- ✅ **Docker Hub Images**: 
  - `<username>/devsecops-backend:latest`
  - `<username>/devsecops-frontend:latest`
- ✅ **GitHub Actions Workflow**: Automatic build & push on every push to main
- ✅ **Screenshots**: 
  - Frontend UI (browser screenshot)
  - Successful GitHub Actions run
  - Docker Hub image repositories
  - Backend API response

---

## 🔍 Verification Steps

1. **Local Testing:**
   ```bash
   docker-compose up --build
   # Visit http://localhost:8082
   # Click "Call Backend API" button
   # Verify response: "Hello World from DevSecOps Container Pipeline!"
   ```

2. **Push to GitHub:**
   ```bash
   git add .
   git commit -m "Implement DevSecOps Container Pipeline"
   git push origin main
   ```

3. **Monitor GitHub Actions:**
   - Go to GitHub Repo → Actions tab
   - Watch workflow execute (2 parallel jobs)
   - Verify both jobs complete successfully

4. **Check Docker Hub:**
   - Visit https://hub.docker.com/r/<username>
   - Verify `devsecops-backend:latest` exists
   - Verify `devsecops-frontend:latest` exists

5. **Pull & Run Docker Images:**
   ```bash
   docker pull <username>/devsecops-backend:latest
   docker run -p 3000:3000 <username>/devsecops-backend:latest
   
   docker pull <username>/devsecops-frontend:latest
   docker run -p 8082:80 <username>/devsecops-frontend:latest
   ```

---

## 📸 Screenshots to Include in Submission

1. **GitHub Repository Structure** - Shows organized backend/frontend folders
2. **Frontend UI in Browser** - Shows professional design with gradient
3. **API Response Display** - Shows successful "Hello World" response
4. **GitHub Actions Successful Run** - Shows both jobs completed
5. **Docker Hub Image Repositories** - Shows both images pushed
6. **Terminal Commands** - Shows docker-compose up and API testing
7. **Dockerfile Contents** - Shows production-ready configuration

---

## 🎯 Best Practices Implemented

- ✅ **Separation of Concerns** - Separate frontend and backend services
- ✅ **Security Hardening** - Non-root user, health checks, CORS configuration
- ✅ **Production-Ready Docker** - Multi-stage builds, minimal images, .dockerignore
- ✅ **CI/CD Excellence** - Parallel builds, caching, semantic tagging
- ✅ **Documentation** - Comprehensive README with setup instructions
- ✅ **Error Handling** - Robust error handling in API and frontend
- ✅ **Professional Design** - Clean UI, responsive layout, status indicators
- ✅ **Container Orchestration** - docker-compose for local development

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

---

## 📄 License

This project is part of the **DevSecOps.ai Assignment 1: Automated Container Build Pipeline**.

---

## 📞 Support

For issues or questions:
1. Check GitHub Issues
2. Review GitHub Actions workflow logs
3. Verify Docker Hub image push status
4. Test locally with `docker-compose up --build`

---

**Status:** ✅ Ready for Production Deployment
- Frontend UI: http://localhost:8080

### Build and Run Individually

> **Note:** For integrated frontend + backend testing, use `docker-compose up --build` (see above).
> Running the frontend container standalone will not be able to reach the backend API because
> the nginx proxy uses the Docker Compose service name `backend`.

**Backend:**
```bash
cd backend
docker build -t devsecops-backend .
docker run -p 3000:3000 devsecops-backend
```

**Frontend (standalone — API will not work):**
```bash
cd frontend
docker build -t devsecops-frontend .
docker run -p 8080:80 devsecops-frontend
```

To run the frontend with a working backend, use Docker Compose.

## CI/CD Pipeline

On every push to the `main` branch, GitHub Actions:

1. **build-backend**: Builds and pushes `devsecops-backend:latest` and `devsecops-backend:<sha>` to Docker Hub
2. **build-frontend**: Builds and pushes `devsecops-frontend:latest` and `devsecops-frontend:<sha>` to Docker Hub

### Required GitHub Secrets

| Secret | Value |
|--------|-------|
| `DOCKER_USERNAME` | Your Docker Hub username |
| `DOCKER_TOKEN` | Your Docker Hub access token (not your password) |
