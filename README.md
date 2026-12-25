# EsateFlow-ai
AI-powered real estate CRM and automation platform featuring intelligent lead qualification, property matching, conversational AI, and automated site visit scheduling. Built with React, Express.js, MongoDB, Gemini AI, n8n, Telegram, and Google Calendar.


# EstateFlow AI

EstateFlow AI is an AI-powered real estate CRM and automation system designed to simplify lead management, property recommendations, and site visit scheduling.

The project combines a web-based CRM dashboard with an AI assistant that handles customer enquiries through Telegram. It uses Gemini AI for understanding customer requirements and n8n for automating workflows.

## Features

### AI Assistant

- Handles customer enquiries through Telegram.
- Extracts customer requirements such as location, budget, property type, and purchase or rental preference.
- Recommends properties based on customer requirements.
- Asks follow-up questions when information is missing.
- Checks availability and schedules site visits using Google Calendar.

### CRM Dashboard

- Overview of leads, properties, and site visits.
- Property listing and management.
- Lead management and status tracking.
- Site visit management.
- Conversation history interface.
- Automation monitoring interface.
- User registration and authentication.

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | React.js, Vite, Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| AI Model | Google Gemini |
| Workflow Automation | n8n |
| Communication | Telegram Bot API |
| Scheduling | Google Calendar API |
| Development Tools | Docker, ngrok, Git |

## System Architecture

The application is divided into three main components:

- **Frontend:** Provides a CRM dashboard for managing real estate operations.
- **Backend:** Handles authentication, REST APIs, database operations, and application logic.
- **Automation:** Uses n8n workflows to process customer enquiries, qualify leads, recommend properties, and schedule site visits.

Both the backend and n8n workflows use a shared MongoDB database.

## How It Works

1. A customer sends a property enquiry through Telegram.
2. The n8n workflow receives the message.
3. Gemini AI processes the message and extracts relevant customer requirements.
4. Customer information is stored or updated in MongoDB.
5. The property matching workflow searches for suitable properties.
6. Matching properties are sent to the customer through Telegram.
7. If the customer requests a site visit, the workflow checks calendar availability.
8. An available appointment is booked and stored in the database.

The CRM dashboard is being integrated with the backend to provide a centralized interface for managing these operations.

## Project Structure

    EstateFlow-AI/
    ├── Frontend/
    │   ├── src/
    │   ├── public/
    │   └── package.json
    ├── Backend/
    │   ├── src/
    │   └── package.json
    ├── .gitignore
    └── README.md

The n8n automation consists of two main workflows:

- Estate AI Assistant
- Property Matching

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB Atlas
- Docker Desktop
- n8n
- Gemini API key
- Telegram bot credentials
- Google Calendar API credentials

### Frontend Setup

    cd Frontend
    npm install
    npm run dev

The frontend runs on `http://localhost:5173` by default.

### Backend Setup

    cd Backend
    npm install
    npm run dev

The backend runs on `http://localhost:5000`.

Configure the required environment variables in the backend `.env` file before starting the server.

### Database

The application uses MongoDB Atlas with the following existing collections:

- `properties`
- `Leads`
- `SiteVisits`

The database is shared between the Express backend and n8n workflows.

### n8n Setup

Run n8n using Docker and import the automation workflows if available in the repository.

Configure the MongoDB, Gemini, Telegram, and Google Calendar credentials before activating the workflows.

For local development, ngrok can be used to expose the Telegram webhook endpoint.

## Current Development Status

- [x] AI-powered Telegram assistant
- [x] Automated lead qualification
- [x] Property matching workflow
- [x] Automated site visit booking
- [x] MongoDB integration with n8n
- [x] CRM dashboard UI
- [x] Express backend setup
- [x] Database models
- [x] Backend authentication
- [ ] REST API implementation
- [ ] Frontend and backend integration
- [ ] Backend and automation integration
- [ ] End-to-end testing
- [ ] Cloud deployment

## Future Improvements

- Website-based AI assistant.
- Automated customer follow-ups.
- Property recommendation improvements.
- Lead scoring and analytics.
- Multi-agent support for real estate operations.

## Purpose

I built this project to explore how large language models, workflow automation, and full-stack development can be combined to solve practical business problems.

The main focus is integrating AI into existing business operations rather than building a standalone chatbot.

## Author

Shashank Shekhar

## Project Status

Under active development.
