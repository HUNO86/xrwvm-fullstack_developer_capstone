# Best Cars Dealership – Full-Stack Developer Capstone Project

**Project name:** Best Cars Dealership Review Portal

This repository contains the IBM Full-Stack Developer Capstone project. Best Cars is a national car retailer in the U.S. with dealership branches across many states. The web application lets users:

- view the list of all dealerships, or filter them by state
- see the details and customer reviews of a dealership
- register, log in and log out
- post a review for a dealership (logged-in users only); each review is analysed by a sentiment-analysis microservice

## Architecture

| Component | Technology | Folder |
| --- | --- | --- |
| Frontend (Login, Register, Dealers, Dealer, Post Review) | React | `server/frontend` |
| Static pages (Home, About Us, Contact Us) | HTML + Bootstrap | `server/frontend/static` |
| Main web application and user management | Django + SQLite | `server/djangoproj`, `server/djangoapp` |
| Dealerships and reviews API | Node.js + Express + MongoDB | `server/database` |
| Sentiment analyzer | Flask + NLTK VADER (IBM Cloud Code Engine) | `server/djangoapp/microservices` |
| Car makes and models | Django models (SQLite) | `server/djangoapp/models.py` |

## CI/CD

GitHub Actions (`.github/workflows/main.yml`) lints the Python code with flake8 and the JavaScript code with JSHint on every push and pull request to `main`.

## Deployment

The application is containerised (`server/Dockerfile`) and deployed to Kubernetes / IBM Cloud Code Engine using `server/deployment.yaml`.
