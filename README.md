# Best Cars Dealerships - Full Stack Capstone Project

Project name: **Best Cars Dealerships**

A full stack web application for a national car retailer in the United States.
Customers can browse dealerships, filter them by state, read dealer reviews
with sentiment analysis, and post their own reviews after logging in.

## Architecture

- **Django** application (`server/`) serving the static pages and the REST proxy
  endpoints (login, logout, registration, dealers, reviews, car makes and models).
- **React** front end (`server/frontend/`) for the login, registration, dealers,
  dealer details and post review pages.
- **Express and MongoDB** back end (`server/database/`) storing dealerships and
  reviews.
- **Flask sentiment analyzer** microservice (`server/djangoapp/microservices/`)
  deployed on IBM Cloud Code Engine.
- **GitHub Actions** workflow (`.github/workflows/main.yml`) linting the Python
  and JavaScript code on every push.

## Running locally

```
cd server/database && docker build . -t nodeapp && docker-compose up
cd server && pip install -r requirements.txt
python manage.py makemigrations && python manage.py migrate
python manage.py runserver
```
