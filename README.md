# FreelanceFinder

> A full-stack marketplace prototype for clients to publish projects and freelancers to discover work, submit proposals, and collaborate.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-18-339933?logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-6-47A248?logo=mongodb&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-Realtime-010101?logo=socketdotio&logoColor=white)

FreelanceFinder brings project listings, applications, and client-freelancer workflows into one web application. The repository contains a React client, an Express API, a MongoDB data store, and a Socket.IO chat service.

## Project Status

- **Status:** Full-stack marketplace prototype
- **Core workflows:** Registration, project posting, proposals, applications, and realtime chat
- **Deployment:** Docker Compose for local development
- **Current focus:** Hardening authentication, validation, testing, and deployment readiness

## Features

- Register and sign in as a client or freelancer
- Create and browse projects, including project budgets and required skills
- Submit proposals and track applications
- Manage freelancer profiles and project progress
- Exchange project messages through Socket.IO
- Review users, projects, and applications through the admin interface

## Project Achievements

- Delivered distinct client, freelancer, and admin workflows in a single React application.
- Implemented the core marketplace lifecycle: project posting, proposal/application handling, and project progress management.
- Added real-time project chat using Socket.IO, with MongoDB persistence for application data.
- Packaged the web client, API, and database for local startup with Docker Compose.

## Architecture

| Component | Technologies | Responsibilities |
| --- | --- | --- |
| Client | React 18, React Router, Axios | Role-specific screens for clients, freelancers, and admins |
| API | Node.js 18, Express, Mongoose | User, project, application, and workflow endpoints |
| Database | MongoDB 6 | Persistent application data |
| Realtime | Socket.IO | Project chat updates |

## Run with Docker Compose

Docker and the Docker Compose plugin are required.

```bash
git clone https://github.com/kallaguntabalaji12/Freelancefinder.git
cd Freelancefinder
docker compose up --build
```

When the containers are ready, open:

- **Web app:** http://localhost:3000
- **API:** http://localhost:6001
- **MongoDB:** `mongodb://localhost:27017`

Compose starts MongoDB, the API, and the web client. MongoDB data is stored in a named volume. To stop the services, run `docker compose down`.

## Configuration

The API reads `MONGO_URI` and `PORT` from its environment. The Compose configuration supplies container-compatible defaults; `.env.example` is provided as a reference for local development.

## Repository Layout

```text
.
├── client/                 # React application
├── server/                 # Express API, Mongoose models, Socket.IO handler
├── Document/               # Project documentation
├── Video Demo/             # Demo link
├── docker-compose.yml
└── .env.example
```

## Demo

See the [project video demonstration](https://drive.google.com/drive/folders/1lo1IA5w5LfTLBV3IhajR3ZjkMqdBCIOx?usp=sharing).

## Development Notes

This repository is a portfolio/academic project, not a production-ready marketplace. Before exposing it to the public internet, review authentication and authorization, CORS policy, request validation, error handling, and secret management.

## Author

[Balaji Kallagunta](https://github.com/kallaguntabalaji12) · [LinkedIn](https://www.linkedin.com/in/balajikallagunta4425/)
