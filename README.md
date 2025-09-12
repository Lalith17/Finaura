# Finaura: AI-Powered Financial Assistant

## Project Overview

This project is an AI-powered financial assistant that provides users with a unified and personalized view of their financial life. Leveraging advanced AI orchestration, secure financial data aggregation, and conversational interfaces, the assistant enables smarter financial decisions through deep insights, scenario simulations, and proactive coaching.

The system integrates:

- A development Fi MCP server (**fi-mcp-dev**) providing dummy financial data.
- **Airia**, an AI orchestration platform for managing intelligent AI agents.
- **FastAPI** backend for API management.
- **MongoDB** for data persistence.
- **Auth0** for secure user authentication.

## Features

- Aggregate financial data across multiple sources (bank accounts, SIPs, loans, EPF).
- Deliver AI-powered insights and personalized financial advice via Airia agents.
- Secure authentication with Auth0.
- Scalable backend with FastAPI and MongoDB.
- Supports chat, web, and voice interfaces.
- Proactive alerts for unusual transactions or optimization opportunities.

## Technologies

| Component        | Technology                  |
| ---------------- | --------------------------- |
| Financial APIs   | fi-mcp-dev (Go)             |
| AI Orchestration | Airia                       |
| Backend          | FastAPI (Python)            |
| Database         | MongoDB                     |
| Authentication   | Auth0                       |
| Frontend         | React / Streamlit / Flutter |

## Setup Instructions

1. **Deploy fi-mcp-dev**

   - Clone and run the fi-mcp-dev server locally/cloud:
     ```
     git clone https://github.com/epiFi/fi-mcp-dev
     cd fi-mcp-dev
     FI_MCP_PORT=8080 go run .
     ```

2. **Setup Backend**

   - Create Python virtual environment and install dependencies:
     ```
     python -m venv venv
     source venv/bin/activate
     pip install -r requirements.txt
     ```
   - Configure environment variables for Auth0 and Airia.
   - Start FastAPI backend:
     ```
     uvicorn main:app --reload
     ```

3. **Setup MongoDB**

   - Install and run MongoDB locally or use cloud instance.
   - Configure connection in backend config.

4. **Integrate Airia**

   - Obtain API keys.
   - Add Airia agent orchestration in FastAPI backend.

5. **Run Frontend**
   - Develop or launch UI connected to API endpoints.

## Usage

- Authenticate users via Auth0 login.
- Backend fetches financial data from fi-mcp-dev.
- Airia agents process queries and provide AI-driven insights.
- Results returned to frontend for display.

## Security & Privacy

- All user data is handled securely with robust authentication.
- Sessions and tokens managed securely via Auth0.
- Financial data fetched only after proper authentication.
