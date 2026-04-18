# fullstack_developer_capstone
- project name: fullstack_developer_capstone

## Project Overview
This repository contains the work completed for the Full-stack application development capstone project. The national car retailer, Cars Dealership, requested a responsive web application to serve as their online portal.

## Architecture
The project utilizes a microservices architecture with the following technology stack:
- **Frontend**: React.js, HTML, CSS, Bootstrap
- **Backend**: Django, Flask (Microservices)
- **Database**: SQLite (Django), MongoDB (Node.js/Express)
- **Deployment**: Docker, Kubernetes, IBM Cloud Code Engine

## Key Features
- View all dealership branches nationwide
- Filter dealerships by State
- View customer reviews for specific dealerships
- Authenticate (Login/Register) users
- Post new reviews (for logged-in users)
- Sentiment analysis of reviews using an external AI microservice

## CI/CD
Continuous Integration and Continuous Deployment (CI/CD) pipelines were implemented using **GitHub Actions**. Every push to the `main` branch triggers automated linting, testing, and container deployment.

## Running Locally

To run the Django server:
```bash
cd server
python -m pip install -r requirements.txt
python manage.py runserver
```

To run the React frontend:
```bash
cd server/frontend
npm install
npm start
```
