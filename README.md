# Trip Planer

Full-stack travel itinerary planner with a React client, Express API, and PostgreSQL-ready backend.

## Overview
Trip Planer guides users through travel preferences, assembles itinerary ideas from curated venue data, and exposes itinerary and planning endpoints.

## Key features
- React/Vite travel planning interface
- Express planning and itinerary API routes
- Curated venues and place images
- PostgreSQL schema and database helpers
- Vercel API route adapters

## Architecture and workflow
```text
┌────────┐ → ┌────────────┐ → ┌────────────┐ → ┌───────────┐
│ React  │   │ API/Express│   │ Planner +  │   │ Itinerary │
│ client │   │            │   │ venue data │   │ response  │
└────────┘   └────────────┘   └────────────┘   └───────────┘
```

No ML model is present.

## Tech stack
React, Vite, Node.js, Express, PostgreSQL, Vercel, and JavaScript.

## Repository structure
frontend contains the Vite client. backend contains the Express planner, schema, and venue data. api contains Vercel functions.

## Installation and setup
Install frontend and backend dependencies separately, configure database values in a local environment file, initialize the schema, then run the backend and Vite client.

## API reference
api/plan.js plans a trip. api/itineraries exposes saved itineraries. api/auth.js handles authentication-related requests. api/ping.js provides a health check.

## Docker deployment
Use separate containers for frontend, backend, and PostgreSQL. Configure the backend with its database connection environment variable; do not commit credentials.

## License
MIT. See LICENSE.
