# Multi-Environment Application (`MultienvApp-main`)

A containerized multi-environment (Development & Production) ticket/todo application built with a **React** frontend, two **Flask + PyMongo** backends (`dev` and `prod`), and isolated **MongoDB** databases orchestrated with **Docker Compose**.

---

## Project Structure

```text
MultienvApp-main/
├── docker-compose.yml
├── README.md
├── backend/
│   ├── dev/
│   │   ├── templates/
│   │   │   └── index.html
│   │   ├── app.py
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── .env
│   └── prod/
│       ├── templates/
│       │   └── index.html
│       ├── app.py
│       ├── requirements.txt
│       ├── Dockerfile
│       └── .env
└── frontend/
    ├── public/
    ├── src/
    │   ├── pages/
    │   │   ├── Home.js
    │   │   └── Tickets.js
    │   └── App.js
    ├── package.json
    ├── Dockerfile
    ├── .dockerignore
    └── .env
```

---

## Services & Ports

| Service | Container Name | Port | Purpose |
| :--- | :--- | :--- | :--- |
| `frontend` | `multienv-frontend` | `3000` | React UI (`/`, `/dev`, `/prod`) |
| `backend-dev` | `multienv-backend-dev` | `3001` | Flask Development API & Web UI |
| `backend-prod` | `multienv-backend-prod` | `3002` | Flask Production API & Web UI |


---

## Environment Configuration

- **Backend Dev (`backend/dev/.env`)**:
  ```env
  PORT=3001
  MONGO_URI=mongodb://mongo-dev:27017/multienv_dev
  ```
- **Backend Prod (`backend/prod/.env`)**:
  ```env
  PORT=3002
  MONGO_URI=mongodb://mongo-prod:27017/multienv_prod
  ```
- **Frontend (`frontend/.env`)**:
  ```env
  PORT=3000
  WATCHPACK_POLLING=true
  ```

---

## Prerequisites

- **Docker Desktop** installed and running (with Linux containers / WSL 2 enabled on Windows).

---

## Step-by-Step Procedure

### Step 1: Start Docker Desktop
1. Open **Docker Desktop** from the Windows Start menu.
2. Wait until Docker Desktop shows the Linux engine is running.
3. Verify Docker is ready:
   ```powershell and VS code 
   docker info
   ```

### Step 2: Navigate to the Project Directory
```powershell and VS code 
cd "C:\Python Code\Python\MultienvApp-main"
```

### Step 3: Build and Start All Containers
Run Docker Compose to build the images and start all 5 services:
```powershell and VS code 
docker compose up --build
```
*(Or run in detached/background mode with `docker compose up -d --build`.)*

### Step 4: Verify Running Containers
Check that all 5 containers (`multienv-frontend`, `multienv-backend-dev`, `multienv-backend-prod`, `multienv-mongo-dev`, `multienv-mongo-prod`) are `Up`:
```powershell and VS code 
docker compose ps
```


### Step 5: Test End-to-End Data Flow
1. Open **`http://localhost:3001/`**      add a sample ticket.
2. Open **`http://localhost:3000/dev`** — the ticket will appear under **Pending Tickets**.
3. Open **`http://localhost:3002/`**      add a sample ticket.
4. Open **`http://localhost:3000/prod`** — the Prod ticket will appear independently of Dev.

### Step 6: Inspect Stored Backend Data



- **Via Backend JSON API**:
  ```
   http://localhost:3001/api/tickets 
   http://localhost:3002/api/tickets 
  ```

- **Via MongoDB Compass (GUI)**:
  - Dev: `mongodb://localhost:27017/multienv_dev`
  - Prod: `mongodb://localhost:27018/multienv_prod`

---



## Screenshots

### 1. Frontend Home (`http://localhost:3000`)
![Frontend Home](./screenshots/01-frontend-home.png)

### 2. Dev Backend UI (`http://localhost:3001`)
![Dev Backend UI](./screenshots/02-backend-dev-ui.png)

### 3. Prod Backend UI (`http://localhost:3002`)
![Prod Backend UI](./screenshots/03-backend-prod-ui.png)

### 4. Frontend Dev Tickets (`http://localhost:3000/dev`)
![Frontend Dev Tickets](./screenshots/04-frontend-dev-tickets.png)

### 5. Frontend Prod Tickets (`http://localhost:3000/prod`)
![Frontend Prod Tickets](./screenshots/05-frontend-prod-tickets.png)

### 6. Dev Backend API (`http://localhost:3001/api/tickets`)
![Dev Backend API](./screenshots/06-backend-dev-api.png)

### 7. Prod Backend API (`http://localhost:3002/api/tickets`)
![Prod Backend API](./screenshots/07-backend-prod-api.png)

### 8. Docker Containers & Workspace (`docker ps`)
![Docker Containers and Workspace](./screenshots/08-docker-ps-workspace.png)

---

## Troubleshooting


- **`Bind for 0.0.0.0:3001 failed: port is already allocated`**:
  Run `docker compose down` to clean up stale containers/networks, then run `docker compose up -d`.
