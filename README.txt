Iris Flower Predictor — How to Run
Project Overview

This is a simple end-to-end ML project:

Backend: FastAPI API serving a trained Logistic Regression model.

Frontend: Simple HTML page with input fields for Iris flower features.

Docker: Backend is containerized for portability.

Workflow: Enter flower measurements → API predicts the class → result displayed in the browser.

Prerequisites

Python 3.11+ (for training the model / frontend HTTP server)

Docker Desktop installed and running

Internet browser (Chrome, Firefox, etc.)

Project Structure
ml_project/
│
├─ backend/
│   ├─ train_model.py     # Trains the model
│   ├─ main.py            # FastAPI backend API
│   ├─ model.pkl          # Saved trained model (after running train_model.py)
│   ├─ requirements.txt
│   └─ Dockerfile         # Builds backend container
│
├─ frontend/
│   └─ index.html         # Simple web page for user input

Step 1: Train the Model (once)

Open terminal in the backend/ folder.

Run:

python3 train_model.py


This will create model.pkl in the same folder.

You only need to do this once unless you retrain.

Step 2: Build and Run Backend Docker Container

Open a terminal in the backend/ folder.

Build Docker image:

docker build -t iris-backend .


Run Docker container:

docker run -p 8000:80 iris-backend


Backend API now runs at: http://localhost:8000/predict

Keep this terminal open while using the web app.

Step 3: Run Frontend Web Page

Open another terminal in the frontend/ folder (or the project root).

Start a simple HTTP server:

python3 -m http.server 8080


Open your browser and navigate to:

http://localhost:8080


You should see the file listing. Click on frontend/index.html → your web app opens.

Step 4: Use the Predictor

Enter the 4 Iris flower measurements:

Sepal length

Sepal width

Petal length

Petal width

Click Predict.

The predicted class will appear below the form on the web page.

Notes / Tips

Backend must be running (Docker) while using the frontend.

Frontend must be served via HTTP (python3 -m http.server) — opening file:// directly may cause CORS issues.

If you change main.py or requirements.txt, rebuild the Docker image.

Optional: Later, you can Dockerize the frontend or use Docker Compose to run frontend + backend together.

Summary of Terminals

Terminal 1: Backend Docker container (docker run -p 8000:80 iris-backend)

Terminal 2: Frontend HTTP server (python3 -m http.server 8080)

Then open browser → enter inputs → see predictions.