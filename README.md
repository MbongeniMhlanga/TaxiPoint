# TaxiPoint

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-20232A?style=for-the-badge&logo=vite&logoColor=646CFF" alt="Vite" />
  <img src="https://img.shields.io/badge/TypeScript-20232A?style=for-the-badge&logo=typescript&logoColor=3178C6" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-20232A?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" />
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Spring_Boot-20232A?style=for-the-badge&logo=springboot&logoColor=6DB33F" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Java-20232A?style=for-the-badge&logo=openjdk&logoColor=F89917" alt="Java" />
  <img src="https://img.shields.io/badge/PostgreSQL-20232A?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/PostGIS-20232A?style=for-the-badge&logo=postgresql&logoColor=4169E1" alt="PostGIS" />
</p>

---

## 1. Problem Statement

Public transport in Johannesburg, particularly minibus taxis, operates in a largely informal and fragmented ecosystem:

- Taxi rank information is not centralized
- Routes, fares, and operating hours are often unclear or outdated
- There is no real-time visibility into incidents or disruptions
- Commuters rely heavily on word-of-mouth or physical presence
- No structured way exists for users to correct inaccurate data

This results in:

- Inefficiency for commuters
- Poor decision-making
- Safety risks due to lack of real-time information

---

## 2. Solution Overview

TaxiPoint is a real-time, community-driven transport intelligence platform designed to:

- Digitize taxi rank data across Johannesburg
- Provide map-based discovery of taxi ranks and routes
- Enable real-time incident reporting
- Support crowdsourced data correction with moderation workflows
- Deliver live updates via WebSockets
- Provide a database-grounded AI commuter assistant

The platform consists of:

- Web Application (React)
- Mobile Application (React Native / Expo)
- Backend API (Spring Boot)
- Geospatial Database (PostgreSQL + PostGIS)
- Real-time messaging layer (WebSockets)

---

## 3. Key Features

### 3.1 Taxi Rank Discovery

- Map-based visualization using geospatial queries (PostGIS)
- Rank metadata:
  - Routes served
  - Estimated fares
  - Operating hours
  - Facilities

### 3.2 Real-Time Incident Reporting

- Users can report:
  - Delays
  - Safety issues
  - Route disruptions
- Broadcast to clients via WebSockets

### 3.3 Crowdsourced Data Correction

- Users submit corrections to rank data
- Moderation workflow:
  - Submission -> Review -> Approval/Reject
- Voting system to support decision-making

### 3.4 Authentication & Security

- JWT-based authentication
- Role-based access control (RBAC)
- Secure password reset via token system

### 3.5 TaxiPoint Assistant

TaxiPoint Assistant is an AI commuter support experience available in the web application. It helps users with:

- Taxi-rank discovery and route questions
- Fares, operating hours, facilities, addresses, and contact details
- Current unresolved incidents and delays
- Navigating and using the TaxiPoint application
- Contacting support and submitting data corrections

The assistant is grounded in TaxiPoint's PostgreSQL data before each Gemini request. It receives relevant active taxi-rank records, unresolved incidents, and verified application guidance. It is instructed not to invent transport information and to clearly state when information is unavailable.

---

## 4. System Architecture

### 4.1 High-Level Architecture

```text
Client (Web / Mobile)
        |
REST API (Spring Boot)
        |
Service Layer (Business Logic)
        |
Persistence Layer (JPA)
        |
PostgreSQL + PostGIS
```

AI assistant flow:

```text
User question
      |
POST /api/ai/chat
      |
Taxi-rank and incident context retrieval
      |
Gemini API (server-side)
      |
Grounded commuter response
```

Real-time updates:

```text
Client <-> WebSocket Gateway (STOMP / SockJS)
```

---

## 5. Technology Stack

| Layer | Technology |
| --- | --- |
| Web | React, Vite, TypeScript, Tailwind CSS |
| Mobile | React Native, Expo |
| Backend | Spring Boot, Spring Security, JPA |
| Database | PostgreSQL, PostGIS, JSONB |
| Realtime | WebSockets (STOMP, SockJS) |
| Messaging | Java Mail, SendGrid |
| Auth | JWT |
| AI | Google Gemini API |

---

## 6. Database Design (Production Perspective)

The system follows relational modeling principles with controlled denormalization where necessary.


### Database 


The formal ERD is available here:

![TaxiPoint database ERD](docs/database-structure.svg)

### 6.1 Core Entities

- `users`
- `taxi_ranks`
- `incidents`
- `correction_submissions`
- `correction_votes`
- `password_reset_tokens`

### 6.2 Design Principles Applied

- Separation of concerns
  - Core data vs user-generated vs system tokens
- Auditability
  - `created_at`, `updated_at`, `reviewed_at`
- Soft workflows
  - Corrections stored independently before approval
- Controlled denormalization
  - Email stored alongside FK for resilience

### 6.3 Relationship Summary (Formal ERD Interpretation)

#### Strong Relationships (Foreign Keys)

- A User can submit many Correction Submissions
- A User can review many Correction Submissions
- A Taxi Rank can have many Correction Submissions
- A Correction Submission can have many Votes
- A User can cast many Votes

#### Weak / Lookup Relationships

- `password_reset_tokens.email -> users.email`
  - No FK constraint, intentional for decoupling auth flow
- `incidents.reporter`
  - Stored as text for anonymity and flexibility

### 6.4 Why This ERD is Production-Ready

- Avoids over-constraining the system
- Supports eventual consistency
- Enables moderation workflows
- Designed for high read and moderate write workloads

## 6.5 System analysis and UML diagrams

The complete implementation-aligned documentation is available in [docs/system-analysis.md](docs/system-analysis.md).

### Use Cases

Implemented use cases, actors, permissions, and endpoint traceability are documented in the system analysis document.

### Use Case Diagram

See the [Use Case Diagram](docs/system-analysis.md#2-use-case-diagram).

### Activity Diagram

See the [Activity Diagram](docs/system-analysis.md#3-activity-diagram-incident-reporting-and-live-update).

### Entity Relationship Diagram (ERD)

See the [Entity Relationship Diagram](docs/system-analysis.md#4-entity-relationship-diagram).

The existing visual ERD is also available at [docs/database-structure.svg](docs/database-structure.svg).

### Component Diagram

See the [Component Diagram](docs/system-analysis.md#5-component-diagram).

### Deployment Diagram

See the [Deployment Diagram](docs/system-analysis.md#6-deployment-diagram).

The system analysis document also includes:

- implemented use cases and actor/permission boundaries
- web/mobile/backend feature traceability and documented gaps

The diagrams are written in Mermaid so they can be rendered directly by GitHub, compatible IDEs, or Mermaid tooling.

---

## 7. Security Considerations

- JWT authentication with expiration
- Password hashing with BCrypt
- Email-based password reset tokens
- Input validation on all endpoints
- Role-based authorization for admin actions

---

## 8. Scalability & Performance

- Connection pooling via HikariCP
- Geospatial indexing using PostGIS
- JSONB used for flexible structured data (routes, fares)
- WebSocket architecture supports real-time scaling
- Stateless backend enables horizontal scaling

---

## 9. Setup & Deployment

### Backend

```bash
cd backend/taxipoint/taxipoint
mvn clean install
mvn spring-boot:run
```

### Frontend

```bash
cd frontend/taxipoint
npm install
npm run dev
```

### Mobile

```bash
cd mobile/TaxiPoint
npm install
npx expo start
```

### Notes

- The web frontend points to the deployed backend in `frontend/taxipoint/src/config.ts`
- The mobile app points to the deployed backend and websocket URL in `mobile/TaxiPoint/config.ts`
- If you want to run locally, update those URLs before starting the apps

### AI configuration

The Gemini API key must only be configured on the backend. Never expose it in the web or mobile applications.

```env
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite
```

The assistant endpoint is:

```text
POST /api/ai/chat
```

The endpoint retrieves relevant TaxiPoint data before sending the request to Gemini. `GEMINI_MODEL` is optional; the configured default can be overridden through the environment.

---

## 10. Future Improvements

- AI-based route prediction
- Fare estimation using historical data
- Offline-first mobile support
- Push notifications for incidents
- Admin analytics dashboard

---

## 11. Conclusion

TaxiPoint transforms an informal, fragmented transport system into a structured, real-time digital platform.

It demonstrates:

- Full-stack system design
- Real-time architecture
- Geospatial data handling
- Production-grade backend practices

---


