# fullstack_developer_capstone - Cars Dealership

## Project Name
**fullstack_developer_capstone** (Cars Dealership Full-Stack Web Application)

## Repository Name
`wqsami173/fullstack_developer_capstone`

## Overview
**Cars Dealership** is a full-stack web application built for the **IBM Full-Stack Software Developer Capstone Project (`fullstack_developer_capstone`)**. It allows users to browse car dealerships across the United States, filter dealerships by state, view dealer details and customer reviews, register and authenticate accounts, and submit new dealership reviews with automated sentiment analysis.

## Architecture & Tech Stack
- **Frontend:** React, HTML5, CSS3, Bootstrap
- **Backend Proxy & Authentication:** Django, Django REST Framework, SQLite
- **Dealers & Reviews Microservice:** Node.js, Express, MongoDB
- **Sentiment Analysis Microservice:** Python, Flask
- **Containerization & Deployment:** Docker, Kubernetes, IBM Cloud Code Engine
- **CI/CD:** GitHub Actions (Python Flake8 & JavaScript ESLint workflows)

## Key Features
1. **User Management:** Sign up, login, and logout functionality backed by Django authentication.
2. **Dealership Directory:** View all 50 dealerships nationwide or filter dealerships by state (e.g., Kansas, Texas, Minnesota).
3. **Dealer Details & Reviews:** Inspect dealership information (`full_name`, `short_name`, `address`, `city`, `state`, `zip`, `lat`, `long`) and read verified customer reviews.
4. **Post Reviews with Sentiment Analysis:** Authenticated users can post reviews with car make, model, year, and purchase date, automatically analyzed as `positive`, `neutral`, or `negative`.
