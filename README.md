# CrowdFlow Traffic: Proactive AI-Driven Traffic & Event Management Platform

## Executive Summary
CrowdFlow Traffic is an intelligent, modular, and data-driven platform designed to revolutionize how municipalities and traffic operators manage urban congestion during major events. Traditional traffic management systems are overwhelmingly reactive, addressing bottlenecks only after they have formed. CrowdFlow shifts this paradigm from reaction to prediction. By integrating advanced computer vision, predictive analytics, machine learning, and dynamic routing algorithms, CrowdFlow enables proactive traffic management. It forecasts congestion before an event begins, optimizes resource allocation (such as police headcount and barricade placements), and automatically generates intelligent diversion routes.

## The Problem Statement
Urban centers globally, and particularly rapidly growing metropolises like Bengaluru, suffer from crippling traffic congestion exacerbated by planned and unplanned events. When a major concert, sports match, or political rally occurs, the influx of vehicles and pedestrians quickly overwhelms existing infrastructure. Traffic police and city operators lack the predictive tools necessary to anticipate these localized surges. They rely on outdated, manual processes or generic routing applications that do not account for event-specific road closures or the complex dynamics of crowd-induced congestion. This results in severe gridlock, delayed emergency response times, economic productivity losses, and significant public frustration.

## Market Landscape: Existing Solutions vs. The Gap We Fill
The current market is saturated with solutions that fall short of addressing event-specific traffic dynamics.
*   **Google Maps / Waze**: These platforms are purely reactive. They route users based on real-time data but lack pre-event awareness or the ability to forecast congestion before it happens.
*   **SCOOT / SCATS Signal Systems**: These offer fixed-time optimization or localized adaptive signal control but are entirely unaware of large-scale event contexts or necessary road closures.
*   **Palantir Gotham**: While highly powerful for enterprise data integration, it is not tailored specifically for city traffic management or tactical, on-the-ground resource deployment.
*   **IBI Group Event Traffic Management**: These approaches are heavily consultant-driven, manual, and lack automated, scalable machine-learning predictions.
*   **iTMS (DIMTS Delhi)**: This system is hardware-heavy and lacks sophisticated ML forecasting capabilities.

**The Gap We Fill:** CrowdFlow addresses these shortcomings directly by providing:
1.  **Pre-event ML-based congestion forecast:** Anticipating bottlenecks before the first vehicle arrives.
2.  **Optimal resource recommendations:** Suggesting precise headcounts and barricade placements based on predictive models.
3.  **Automatic diversion route generation:** Instantly mapping out the most efficient detours using real-time graph data.
4.  **Post-event feedback loop & learning:** Continuously retraining our models based on actual outcomes.
5.  **India-first approach:** Specifically built and trained on real Bengaluru event data (ASTRAM dataset).

## System Architecture
CrowdFlow's architecture is a testament to intelligent, modular engineering. The system begins with the **User / Traffic Operator** interfacing with the platform via a web or mobile dashboard to upload incident details and view predictions.

At the core is the **CrowdFlow Orchestrator**, a central API that aggregates results and orchestrates the entire analysis pipeline. It processes inputs through three primary predictive models:
1.  **Object Detection (CrowdFlow AI)**: Utilizing YOLOv8-based detection, this module estimates lane occupancy and analyzes congestion and emergencies by tracking vehicles, people, and roadblocks.
2.  **Road Closure Prediction**: This component predicts the likelihood of necessary road closures, calculates associated risk levels, and generates a closure confidence score.
3.  **Disruption Prediction**: This model forecasts the duration of the disruption, classifies its severity, and estimates expected delays.

These predictions feed into the **Resource Recommendation Engine**, which calculates required manpower, barricade points, identifies the nearest police station, and outputs actionable plans. Concurrently, the **Event-Aware Routing Engine** performs live incident mapping on the OpenStreetMap network, constructs an event-weighted graph, and utilizes Dijkstra's Algorithm to generate optimal diversion routes. This entire pipeline is enriched by external data sources, including historical traffic data, live incident reports, and databases of police stations.

## Minimum Viable Product (MVP) Features
Our MVP focuses on delivering immediate, core value to traffic operators while outlining stretch goals for future development.
*   **Event Input Form (CORE)**: A comprehensive interface capturing event name, type, location, date, time, and expected attendance to seed our predictive models.
*   **Congestion Heatmap (CORE)**: An interactive Folium/Leaflet map that visually represents predicted severity per road segment, allowing operators to see the future of the city's traffic flow.
*   **Resource Recommender (CORE)**: An actionable tool detailing the exact personnel count needed and automatically pinning five optimal locations for barricades to secure the area.
*   **Diversion Route Engine (CORE)**: An algorithmic routing tool that generates the top two alternate routes using OSMnx A* routing optimized on the Bengaluru city graph.
*   **Post-Event Logger (STRETCH)**: A feedback mechanism allowing operators to upload actual congestion data post-event, which the system uses to compute accuracy scores and retrain models.
*   **Historical Comparisons (STRETCH)**: An analytical tool that draws parallels, indicating that "events like this in the past caused X% slowdown," providing valuable context for decision-makers.

## What Makes Us Different: Our 4 Unfair Advantages
CrowdFlow stands apart from any existing technology due to four distinct unfair advantages:
1.  **Predict, Don't React**: While every competitor relies on real-time reactivity, CrowdFlow delivers a 48-hour advance forecast, allowing operators to deploy resources before gridlock occurs.
2.  **Self-Improving AI**: Our system isn't static. A robust post-event accuracy loop continuously retrains our machine learning models, ensuring the platform gets smarter and more accurate with every event managed.
3.  **India-Native Routing**: Unlike Western-centric applications, CrowdFlow is built from the ground up on a real Bengaluru OSMnx graph and the comprehensive ASTRAM event dataset containing 8,173 localized events.
4.  **Actionable Ops Output**: We don't just provide a heatmap and leave the interpretation to the operator. CrowdFlow delivers exact headcounts, named street diversions, and precise GPS coordinates for barricade locations.

## Scalability Beyond Hackathon
Our vision for CrowdFlow extends far beyond a proof-of-concept. We have a clear, multi-phase roadmap to transition from an MVP to a comprehensive city-wide platform.
*   **Phase 1 (Post-Hack)**: We will implement real CCTV integration via YOLO models for live data feeds, establish automated WhatsApp and SMS alerts dispatched directly to deployed officers on the ground, and initiate a pilot program specifically with the Bengaluru Traffic Police.
*   **Phase 2 (3-6 Months)**: We plan a multi-city rollout, expanding operations to megacities like Delhi and Mumbai. This phase includes API integrations with major event ticketing platforms (e.g., BookMyShow) to automatically ingest event data, and the deployment of a reinforcement learning-based diversion engine.
*   **Phase 3 (6-18 Months)**: We will transition to a robust Software-as-a-Service (SaaS) model tailored for municipal corporations. This includes offering insurance and event-venue risk scoring metrics and integrating directly with the National Smart City Mission infrastructure.

**Revenue Model:**
Our business model is anchored in Business-to-Government (B2G) SaaS subscriptions ranging from ₹5L to ₹25L per city annually. Secondary revenue streams include an event-venue risk API based on per-query pricing, and strategic data partnerships with insurance analytics firms.

---

## Technical Setup & Installation

This project consists of a modern web frontend and a Python-based backend API. Follow the instructions below to get both running on your local machine.

### Prerequisites
Make sure you have the following installed on your local machine:
- **Python 3.10+** (for the backend)
- **Node.js** (v18+) and **Bun** (for the frontend, as indicated by the `bun.lock` file). If you don't have Bun, `npm` or `yarn` will also work.

### 1. Running the Backend (FastAPI)
The backend is a Python API using FastAPI and Uvicorn.
1. **Navigate to the Backend directory:**
   ```bash
   cd Backend
   ```
2. **Create and activate a virtual environment (recommended):**
   - **Windows:** `python -m venv .venv` then `.venv\Scripts\activate`
   - **macOS/Linux:** `python -m venv .venv` then `source .venv/bin/activate`
3. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Start the backend server:**
   ```bash
   uvicorn main_api:app --reload --port 7860
   ```
   *The API will be available at `http://localhost:7860`. Interactive API documentation is at `http://localhost:7860/docs`.*

### 2. Running the Frontend (Vite + React)
The frontend is a modern web application built with React, Vite, and Tailwind CSS. It uses Bun as its package manager.
1. **Open a new terminal window**.
2. **Navigate to the Frontend directory:**
   ```bash
   cd Frontend
   ```
3. **Install the dependencies:**
   ```bash
   bun install
   ```
4. **Start the development server:**
   ```bash
   bun run dev
   ```
5. **Access the application:**
   Open the local URL (typically `http://localhost:5173`) in your browser.

### Troubleshooting
- **Port Conflicts:** If port `7860` or `5173` is already in use, change the port in the respective run commands.
- **Missing System Dependencies (Backend):** The backend relies on OpenCV and other spatial libraries. On Windows, ensure you have the necessary C++ build tools installed. On Linux, you may need `libgl1`, `libglib2.0-0`, and `libspatialindex-dev`.
