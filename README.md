# CrowdFlow

This project consists of a modern web frontend and a Python-based backend API. Follow the instructions below to get both running on your local machine.

## Prerequisites

Make sure you have the following installed on your local machine:
- **Python 3.10+** (for the backend)
- **Node.js** (v18+) and **Bun** (for the frontend, as indicated by the `bun.lock` file). If you don't have Bun, `npm` or `yarn` will also work.

---

## 1. Running the Backend (FastAPI)

The backend is a Python API using FastAPI and Uvicorn.

1. **Navigate to the Backend directory:**
   ```bash
   cd Backend
   ```

2. **Create and activate a virtual environment (recommended):**
   - **Windows:**
     ```bash
     python -m venv .venv
     .venv\Scripts\activate
     ```
   - **macOS/Linux:**
     ```bash
     python -m venv .venv
     source .venv/bin/activate
     ```

3. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Start the backend server:**
   ```bash
   uvicorn main_api:app --reload --port 7860
   ```
   *The API will be available at `http://localhost:7860`.*
   *You can view the interactive API documentation at `http://localhost:7860/docs`.*

---

## 2. Running the Frontend (Vite + React)

The frontend is a modern web application built with React, Vite, and Tailwind CSS. It uses Bun as its package manager.

1. **Open a new terminal window** (keep the backend running in the previous one).

2. **Navigate to the Frontend directory:**
   ```bash
   cd Frontend
   ```

3. **Install the dependencies:**
   ```bash
   bun install
   ```
   *(If you are not using Bun, you can use `npm install` instead.)*

4. **Start the development server:**
   ```bash
   bun run dev
   ```
   *(Or `npm run dev` if using npm.)*

5. **Access the application:**
   The terminal will output a local URL (typically `http://localhost:5173`). Open this URL in your browser to view the application.

---

## Troubleshooting

- **Port Conflicts:** If port `7860` (backend) or `5173` (frontend) is already in use, you can change the port in the respective run commands.
- **Missing System Dependencies (Backend):** The backend relies on OpenCV and other spatial libraries. If you encounter errors on Windows, ensure you have the necessary C++ build tools installed. If on Linux, you may need `libgl1`, `libglib2.0-0`, and `libspatialindex-dev`.
