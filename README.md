# 🛡️ SafestPath – Women's Safety Navigator

SafestPath is a women's safety navigation prototype designed to help users explore reported incidents, compare route options, and view safety-related information on an interactive map.

The application combines a React frontend with a FastAPI backend and MongoDB database. It includes incident reporting, route comparison, nearby checkpoint information, emergency contact details, and safety analytics.

## ✨ Key Features

- **Interactive Safety Map:** Displays reported incidents and monitored tollgates/checkpoints using Leaflet.
- **Incident Reporting:** Allows users to submit incident reports with location, type, severity, and an optional description.
- **Route Comparison:** Generates safest-route and shortest-route options based on the application's available data.
- **Safety Score:** Calculates an indicative score using nearby incidents, tollgates, and route distance.
- **Emergency Contacts:** Displays emergency contact information through the application.
- **Safety Analytics:** Summarizes reported incidents, high-risk areas, and monitored checkpoints.
- **Responsive Interface:** Provides navigation and safety information through a React-based UI.

## ⚙️ How It Works

1. The frontend requests incident and checkpoint information from the FastAPI backend.
2. Users can submit an incident report with geographic coordinates and other details.
3. The backend stores incident information in MongoDB.
4. Users enter starting and destination coordinates to request route options.
5. The backend generates route paths and calculates an indicative safety score using available incident and tollgate data.
6. The frontend displays the route information and safety statistics on the map and dashboard.

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript |
| UI | Tailwind CSS, Lucide React |
| Maps | Leaflet, React Leaflet |
| API Communication | Axios |
| Backend | Python, FastAPI, Uvicorn |
| Database | MongoDB, Motor |
| Data Validation | Pydantic |
| Configuration | Python dotenv |

## 🏗️ Project Structure

```text
Woman/
├── backend/
│   ├── server.py
│   ├── requirements.txt
│   └── .env
└── frontend/
    ├── src/
    │   ├── components/
    │   └── App.js
    ├── package.json
    └── .env
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or a compatible version
- Node.js and npm
- MongoDB connection string

### 1. Clone the repository

```bash
git clone https://github.com/meenakshi2776/Woman.git
cd Woman
```

### 2. Configure the backend

Move into the backend directory:

```bash
cd backend
```

Create a `.env` file with your MongoDB configuration:

```env
MONGO_URL=your_mongodb_connection_string
DB_NAME=safestpath
```

Install the Python dependencies:

```bash
pip install -r requirements.txt
```

Start the backend API:

```bash
uvicorn server:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://127.0.0.1:8000`.

Interactive API documentation:

`http://127.0.0.1:8000/docs`

### 3. Configure the frontend

Open a new terminal and move into the frontend directory:

```bash
cd frontend
```

Create a `.env` file and configure the backend URL:

```env
REACT_APP_BACKEND_URL=http://127.0.0.1:8000
```

Install dependencies and start the React application:

```bash
npm install
npm start
```

The frontend will run at the local address displayed in your terminal.

## 🔌 Main API Endpoints

The backend exposes these endpoints under the `/api` prefix:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/` | API welcome message |
| POST | `/api/incidents` | Submit an incident report |
| GET | `/api/incidents` | Retrieve reported incidents |
| GET | `/api/tollgates` | Retrieve monitored checkpoints |
| POST | `/api/routes/calculate` | Calculate route options and safety metrics |
| GET | `/api/emergency-contacts` | Retrieve emergency contact information |
| GET | `/api/stats` | Retrieve safety statistics |

## ⚠️ Important Project Notes

- This is an academic/prototype project, not a certified emergency response or navigation service.
- Route paths are generated using simplified coordinate-based logic; they are not verified road-network directions.
- Safety scores are indicative calculations based on the data available in the application. They do not guarantee that a route or location is safe.
- Sample incident and checkpoint records are included for demonstration.
- Emergency contact information should be independently verified before relying on it.
- Do not use this application as a substitute for local emergency services or real-time safety assistance.

## 👩‍💻 Developer

**Meenakshi Singanamala**

[GitHub](https://github.com/meenakshi2776) · [LinkedIn](https://www.linkedin.com/in/meenakshi-singanamala-610107300/)

---

⭐ If you find this project interesting, consider giving the repository a star!
