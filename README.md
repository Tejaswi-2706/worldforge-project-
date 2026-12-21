# WorldForge – Action-Conditioned Generative World Model Simulator

## 1. Project Overview

WorldForge is an action-conditioned generative world model simulator designed to explore how an environment responds to user actions.

The backend is developed using FastAPI and provides REST APIs for uploading environment images, controlling simulations, receiving movement actions, and tracking simulation statistics.

## 2. Technologies Used

- Python
- FastAPI
- Uvicorn
- REST API
- OpenAPI / Swagger UI
- Logging

## 3. Backend Features

- Environment image upload (PNG and JPEG).
- Image size validation (maximum 5 MB).
- W, A, S, D movement action handling.
- Simulation start and stop controls.
- Environment image retrieval.
- Action history tracking.
- Simulation statistics.
- Backend logging and error handling.

## 4. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | Home |
| GET | `/health` | Check backend health |
| POST | `/upload-image` | Upload environment image |
| POST | `/action` | Receive movement actions |
| POST | `/simulation/start` | Start simulation |
| POST | `/simulation/stop` | Stop simulation |
| GET | `/simulation/status` | Check simulation status |
| GET | `/environment/image` | Retrieve uploaded image |
| GET | `/action/history` | View action history |
| GET | `/simulation/statistics` | View action statistics |

## 5. Installation and Setup

Clone or download the backend repository.

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Alternatively, install them manually:

```bash
pip install fastapi uvicorn python-multipart Pillow
```

Run the backend:

```bash
uvicorn main:app --reload
```

The backend will run at:

http://127.0.0.1:8000

## 6. Access API Documentation

Open the following URL in your browser:

http://127.0.0.1:8000/docs

Swagger UI provides an interactive interface for testing backend APIs.

## 7. Backend Testing

The backend APIs were tested using FastAPI Swagger UI.

Testing results:

- Home and health check APIs returned HTTP 200.
- Valid PNG image upload was successful.
- Invalid TXT file upload was rejected with HTTP 400.
- Valid W, A, S, D actions were accepted during simulation.
- Invalid movement action was rejected with HTTP 400.
- Simulation start and stop operations worked successfully.
- Environment image retrieval was tested successfully.
- Action history and simulation statistics were verified.

All 10 API endpoints were tested successfully, including the invalid-input validation tests.

## 8. Current Implementation Status

The FastAPI backend, image upload, action handling, simulation controls, statistics, logging, and API testing have been implemented and tested.

Integration with the frontend and AI prediction model is a separate pending stage.

## 9. Project Objective

The objective of WorldForge is to build an interactive simulation system in which actions influence the predicted state of an environment using generative world models.
## Backend Integration Progress – 21 December 2026

### Completed
- Implemented FastAPI backend with image upload and validation.
- Added W/A/S/D action handling.
- Added simulation start and stop controls.
- Added simulation status, action history, and statistics endpoints.
- Tested backend API endpoints using Swagger UI.
- Verified Member 2's exported latent data: 184 frames with 128-dimensional latent vectors.
- Reviewed dataset alignment and temporal action sequences for model integration.

### Integration Work in Progress
- Connecting the backend with the action-conditioned AI world model.
- Waiting for the final AI model checkpoint and inference interface.
- Generated-frame prediction and display are pending.
- Actual FPS measurement and continuous frame generation testing are pending.

### Next Steps
1. Integrate the trained AI model with FastAPI.
2. Connect predicted latent vectors to the VAE decoder.
3. Return generated frames to the React frontend.
4. Test action controllability and 30 consecutive generated frames.
