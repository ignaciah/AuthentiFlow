# AuthentiFlow
AuthentiFlow is a high-speed, protocol-based authorization layer for AI agents. It enables them to securely request, obtain, and utilize short-lived capability tokens to perform actions on a user's behalf, delivering trust equivalent to human-level interaction.
The Capability Manager provides a centralized service for managing agent access and permissions. It performs the following key functions:
Agent Identity Management: Assigns a unique identity and API key to each agent.
Capability Request & Approval: Allows agents to request specific capabilities (e.g., "BOOKFLIGHTDEMO") and evaluates policies to determine if the request is auto-approved or requires user confirmation.
Token Issuance: Issues ephemeral JSON Web Tokens (JWT) for approved capabilities, limiting the scope of actions.
Secure Execution: Exposes execution endpoints that strictly require a valid capability token for access.
Audit Logging: Maintains a comprehensive audit log of all requests, approvals, and execution activities.
Technical Architecture

The service is built on a modern, cloud-native stack:
Backend API: Node.js + Express hosted on Google Cloud Run.
Database: Cloud SQL (PostgreSQL).
Frontend Dashboard: Next.js application deployed on Vercel.
Agents: Any LLM or service that interacts with the REST API.
Data Flow

The typical interaction paths are:
User Interaction: [User] -> [Vercel Frontend] -> [Cloud Run API] -> [Cloud SQL]
Agent Interaction: [Agent] -> [Cloud Run API]

