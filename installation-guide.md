# Installation Guide

Welcome to the **DTD (Data-To-Deployment)** project! This guide will help you set up and run the entire ecosystem consisting of:

1. **React Frontend** (Vite)
2. **Node.js Backend** (Express)
3. **Python AI Backend** (FastAPI)

The easiest and recommended way to run this project is via **Docker Compose**, which sets up all three services simultaneously.

---

## 🛠️ 1. Prerequisites

Before you begin, ensure you have the following installed on your machine:

- [Docker](https://www.docker.com/products/docker-desktop/) (Docker Desktop for Windows/Mac, or Docker Engine for Linux)
- [Git](https://git-scm.com/) (to clone the repositories)
- [Bun](https://bun.sh/) (if you plan to run the services locally without Docker)

_(If you plan to run the services without Docker, you will also need Python 3.10+)._

---

## 📂 2. Initial Folder Setup & Git Cloning

To set up the project workspace, follow these steps:

1. **Create a project folder:**
   Create a main folder to house the project (e.g., `DTD-Workspace`):

   ```bash
   mkdir DTD-Workspace
   cd DTD-Workspace
   ```

2. **Add the Docker Compose file:**
   Put the `docker-compose.yml` file directly into this new `DTD-Workspace` folder.

```yml
version: "3.8"
services:
  fastapi-backend:
    build:
      context: ./DTD-AutoML code
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    env_file:
      - ./DTD-AutoML code/.env
    volumes:
      - ./DTD-AutoML code:/app
      - ./output:/app/output
    restart: unless-stopped

  node-backend:
    build:
      context: ./DTD-Website/backend
      dockerfile: Dockerfile
    ports:
      - "4000:4000"
    env_file:
      - ./DTD-Website/backend/.env
    volumes:
      - ./DTD-Website/backend:/app
      - /app/node_modules
    restart: unless-stopped

  frontend:
    build:
      context: ./DTD-Website/frontend
      dockerfile: Dockerfile
    ports:
      - "5173:5173"
    environment:
      - NODE_ENV=development
    volumes:
      - ./DTD-Website/frontend:/app
      - /app/node_modules
    restart: unless-stopped
    depends_on:
      - fastapi-backend
      - node-backend
```

3. **Clone the repositories:**
   Clone both the **DTD-AutoML** and **DTD Website** repositories inside the `DTD-Workspace` folder:

   ```bash
   # Clone the DTD-AutoML repository
   git clone https://github.com/raghaddmahgoub/DTD-AutoML

   # Clone the DTD Website repository
   git clone https://github.com/ahany42/DTD-Website
   ```

   _Your folder structure should look like this:_

   ```text
   DTD-Workspace/
   ├── docker-compose.yml
   ├── DTD-AutoML/
   └── DTD-Website/
   ```

---

## 🔑 3. Environment Variables

This project relies on several external services like MongoDB and Cloudinary. You must create `.env` files in specific directories before starting the containers.

### A. Python Backend (`DTD-AutoML/.env`)

Create a file named `.env` in the `DTD-AutoML` directory and add the following keys:

```env
# MongoDB Connection
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/
MONGO_DB=<your_database_name>

# Cloudinary Setup (Required for EDA images)
CLOUDINARY_URL=cloudinary://<api_key>:<api_secret>@<cloud_name>

# LLM API Keys (Depending on which agents you use)
OPENAI_API_KEY=sk-...
# GOOGLE_API_KEY=...
```

### B. Node.js Backend (`DTD-Website/backend/.env`)

Create a file named `.env` in the `DTD-Website/backend` directory:

```env
PORT=4000
MONGO_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/
JWT_SECRET=your_super_secret_jwt_key

# Cloudinary (If the Node backend also uploads files)
CLOUDINARY_URL=cloudinary://<api_key>:<api_secret>@<cloud_name>
```

---

## 🚀 4. Option A: Running the Project with Docker

Once your `.env` files are configured, open your terminal, navigate to the root directory of the workspace (where `docker-compose.yml` is located), and run:

```bash
docker compose up --build
```

_Note: The `--build` flag ensures that any new dependencies in `package.json` or `requirements.txt` are installed._

### Accessing the Services

Once the terminal shows that the containers are running successfully, you can access the applications in your browser:

- **Frontend (Web App):** [http://localhost:5173](http://localhost:5173)
- **Node.js API:** [http://localhost:4000](http://localhost:4000)
- **Python AI API:** [http://localhost:8000](http://localhost:8000)

---

## ⚡ 5. Option B: Running Locally (Without Docker)

If you prefer not to run the services in Docker containers, you can start them manually. Open a separate terminal for each service and follow the steps below:

### Step 1: Run the DTD Frontend (React)

Enter the DTD frontend directory, install dependencies using Bun, and start the development server:

```bash
cd DTD-Website/frontend
bun install
bun run dev
```

### Step 2: Run the DTD Backend (Node.js)

Enter the DTD backend directory, install dependencies using Bun, and start the server:

```bash
cd DTD-Website/backend
bun install
bun run dev
```

### Step 3: Run the DTD-AutoML Python AI Backend

Enter the DTD-AutoML repository directory, set up your Python environment, install requirements, and run `api.py`:

```bash
cd DTD-AutoML
# (Optional) Create and activate a virtual environment:
python -m venv venv
venv\Scripts\activate      # On Windows
# source venv/bin/activate # On macOS/Linux

pip install -r requirements.txt
python api.py
```

---

## 📂 6. Understanding Volumes & Output

When using Docker, the project uses **volumes** to mount your local code directly into the container.

- **Hot Reloading:** Changes made to the React frontend or Node.js backend files locally will instantly reflect in the running containers.
- **Output Directory:** The Python backend writes intermediate ML pipelines files (like datasets and models) to `D:/Codes/DTD-AutoML/output` (mapped to `/app/output` inside the container). Final plots and images are directly uploaded to **Cloudinary** under the `output/eda` folder.

---

## 🛑 7. Stopping the Project

To stop the running Docker containers, simply press `Ctrl + C` in the terminal where Docker Compose is running.

To tear down the containers completely, run:

```bash
docker compose down
```
