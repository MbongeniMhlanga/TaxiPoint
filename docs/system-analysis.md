# TaxiPoint System Analysis and UML Documentation

This document describes the system that is implemented in the repository as of December 2026. It covers both client applications (web and mobile), the Spring Boot API, PostgreSQL/PostGIS persistence, real-time incident updates, email delivery, geocoding, and the Gemini-powered assistant.

## 1. Implemented use cases

| ID | Use case | Primary actor | Implementation evidence |
| --- | --- | --- | --- |
| UC-01 | Register an account | Visitor | `POST /api/users/register` |
| UC-02 | Sign in and receive a JWT | Visitor | `POST /api/users/login`; JWT filter/security configuration |
| UC-03 | Recover and reset a password | User | Forgot-password, token validation, reset endpoints; email service |
| UC-04 | Browse and search taxi ranks | Visitor/User | Paginated list, search, rank detail and geocoding endpoints |
| UC-05 | Find nearby taxi ranks | User | Location permission in clients; `GET /api/taxi-ranks/nearby` |
| UC-06 | View route, fare, hours and facility information | Visitor/User | Rank DTO and rank detail/fare endpoints |
| UC-07 | Save or remove a favourite rank | User | Favourite controller and `user_favorites` table |
| UC-08 | Report a transport incident | User | Location-aware incident form and `POST /api/incidents` |
| UC-09 | View live unresolved incidents | Visitor/User | Incident list plus STOMP `/topic/incidents` subscription |
| UC-10 | Resolve an incident | Administrator | `PUT /api/incidents/{id}/resolved` |
| UC-11 | Submit a correction to rank data | User | Correction form and `POST /api/submissions` |
| UC-12 | Vote on a correction | User | Confirm/reject endpoint; one vote per user/submission |
| UC-13 | Review, approve or reject corrections | Administrator | Pending queue and review endpoint |
| UC-14 | Ask the TaxiPoint Assistant | Authenticated user | `POST /api/ai/chat`; database context is supplied before Gemini |
| UC-15 | Update profile, password and preferences | User | User PATCH endpoints and account screens |
| UC-16 | Manage ranks and inspect statistics | Administrator (intended) | Rank write endpoints and statistics endpoints; admin dashboard |

The public rank and unresolved-incident reads are intentionally available without authentication. Favourites, corrections, assistant queries, profile changes, and administrative review/incident-resolution actions require authentication; review and resolution require `ROLE_ADMIN`. Statistics are also protected by `ROLE_ADMIN`. Rank create/update currently require authentication only because the controller’s `@PreAuthorize` annotations are commented out; this is documented as a gap below.

## 2. Use-case diagram

```mermaid
flowchart LR
    Visitor([Visitor])
    User([Authenticated user])
    Admin([Administrator])
    Email([Email provider])
    Gemini([Google Gemini API])

    subgraph TaxiPoint[TaxiPoint system]
      UC1((Register / sign in))
      UC2((Recover password))
      UC3((Discover and search ranks))
      UC4((Find nearby ranks))
      UC5((View routes, fares and facilities))
      UC6((Manage favourites))
      UC7((Report and view incidents))
      UC8((Submit correction))
      UC9((Vote on correction))
      UC10((Ask commuter assistant))
      UC11((Manage profile and preferences))
      UC12((Manage ranks and statistics))
      UC13((Review corrections))
      UC14((Resolve incidents))
    end

    Visitor --> UC1
    Visitor --> UC2
    Visitor --> UC3
    Visitor --> UC4
    Visitor --> UC5
    Visitor --> UC7
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6
    User --> UC7
    User --> UC8
    User --> UC9
    User --> UC10
    User --> UC11
    Admin --> UC12
    Admin --> UC13
    Admin --> UC14
    UC2 --> Email
    UC10 --> Gemini
```

## 3. Activity diagram: incident reporting and live update

This is the main real-time commuter flow. The client must have location sharing enabled before it can submit a report.

```mermaid
flowchart TD
    A([Start]) --> B[User opens incident form]
    B --> C{Location sharing enabled?}
    C -- No --> D[Show settings prompt]
    D --> E([End])
    C -- Yes --> F[Capture description and current coordinates]
    F --> G{Description valid?}
    G -- No --> H[Show validation error]
    H --> E
    G -- Yes --> I[POST incident to REST API]
    I --> J{API accepts request?}
    J -- No --> K[Show error and keep form data]
    K --> E
    J -- Yes --> L[Persist incident in PostgreSQL/PostGIS]
    L --> M[Geocode location for a readable address]
    M --> N[Publish incident on STOMP /topic/incidents]
    N --> O[Connected web/mobile clients update their maps]
    O --> P([End])
```

Administrators use a related flow: view active incidents -> select an incident -> call the protected resolve endpoint -> the server marks `resolved=true` -> subscribers remove it from their active incident view.

## 4. Entity relationship diagram

The existing `docs/database-structure.svg` is retained as a visual artifact. The Mermaid ERD below is the source-level interpretation of the JPA entities and their database constraints.

```mermaid
erDiagram
    USERS ||--o{ USER_FAVORITES : saves
    TAXI_RANKS ||--o{ USER_FAVORITES : is_saved_as
    CORRECTION_SUBMISSIONS ||--o{ CORRECTION_VOTES : receives
    USERS ||--o{ CORRECTION_VOTES : casts
    USERS ||--o{ CORRECTION_SUBMISSIONS : submits
    TAXI_RANKS o|--o{ CORRECTION_SUBMISSIONS : concerns
    USERS o|--o{ CORRECTION_SUBMISSIONS : reviews
    USERS o|--o{ PASSWORD_RESET_TOKENS : requests

    USERS {
      bigint id PK
      string name
      string surname
      string email UK
      string password_hash
      string role
      boolean notifications
      boolean sound_alerts
      boolean auto_refresh
      boolean location_sharing
      boolean dark_mode
      datetime created_at
      datetime updated_at
    }
    TAXI_RANKS {
      uuid id PK
      string name UK
      string description
      string address
      point location
      string district
      jsonb routes_served
      jsonb route_fares
      jsonb hours
      string phone
      string currency
      boolean active
      jsonb facilities
      datetime created_at
      datetime updated_at
    }
    INCIDENTS {
      bigint id PK
      string description
      string reporter
      point location
      datetime created_at
      boolean resolved
    }
    USER_FAVORITES {
      bigint id PK
      bigint user_id FK
      uuid taxi_rank_id FK
      datetime created_at
    }
    CORRECTION_SUBMISSIONS {
      uuid id PK
      uuid rank_id
      string rank_name_snapshot
      string correction_type
      text description
      jsonb details
      string status
      int confirmations_count
      int rejections_count
      boolean auto_approved
      bigint submitted_by_user_id
      bigint reviewed_by_user_id
      datetime reviewed_at
      datetime created_at
      datetime updated_at
    }
    CORRECTION_VOTES {
      uuid id PK
      uuid submission_id FK
      bigint voter_user_id FK
      string voter_email
      string vote_type
      datetime created_at
      datetime updated_at
    }
    PASSWORD_RESET_TOKENS {
      bigint id PK
      string token UK
      string email
      datetime expiry_date
      boolean used
      datetime created_at
      datetime updated_at
    }
```

`INCIDENTS` deliberately stores `reporter` as text. `CORRECTION_SUBMISSIONS` and `CORRECTION_VOTES` carry user/rank identifiers without JPA relationships, allowing moderation records and snapshots to survive changes to the referenced records. The one enforced correction constraint is unique `(submission_id, voter_user_id)`. `PASSWORD_RESET_TOKENS.email` is also a logical lookup rather than a foreign key.

## 5. Component diagram

```mermaid
flowchart TB
    subgraph Clients
      Web[React + Vite web application]
      Mobile[React Native + Expo mobile application]
    end

    subgraph Backend[Spring Boot backend]
      Security[JWT filter and role-based security]
      Controllers[REST controllers]
      Services[Business services]
      WS[STOMP / SockJS WebSocket gateway]
      JPA[Spring Data JPA / Hibernate Spatial]
    end

    DB[(PostgreSQL + PostGIS)]
    Email[SMTP / SendGrid]
    Geo[Geocoding provider]
    Gemini[Google Gemini API]

    Web -->|HTTPS REST| Security
    Mobile -->|HTTPS REST| Security
    Web -->|STOMP over WebSocket| WS
    Mobile -->|STOMP over WebSocket| WS
    Security --> Controllers
    Controllers --> Services
    Services --> JPA
    Services --> WS
    JPA --> DB
    Services --> Email
    Services --> Geo
    Services --> Gemini
```

## 6. Deployment diagram

```mermaid
flowchart LR
    Browser[User browser]
    Phone[User Android/iOS device]
    Vercel[Web hosting / Vercel]
    Expo[Expo development or mobile build]
    API[Spring Boot container\nport 2001]
    Neon[(Neon PostgreSQL\nPostGIS + JSONB)]
    SMTP[SMTP / SendGrid]
    Gemini[Google Gemini]
    Geo[Geocoding service]

    Browser --> Vercel
    Vercel -->|HTTPS| API
    Phone -->|HTTPS and WebSocket| API
    Expo -. packages and runs .-> Phone
    API -->|JDBC / TLS| Neon
    API --> SMTP
    API --> Gemini
    API --> Geo
```

The repository’s `docker-compose.yml` packages the backend and frontend together for a container deployment. The backend is configured to use a managed Neon PostgreSQL database, and the frontend container serves the built Vite application through nginx. Production secrets (database password, JWT secret, mail credentials, and Gemini key) must be supplied through environment variables; they should not be committed to source control.

## 7. Feature-to-client traceability

| Capability | Web | Mobile | Backend |
| --- | --- | --- | --- |
| Rank map/list/search and details | Yes | Yes | Yes |
| Nearby ranks and device location | Yes | Yes | Yes |
| Favourites | Yes | Yes | Yes |
| Incident report and live map updates | Yes | Yes | Yes |
| Corrections and correction history | Yes | Yes | Yes |
| Admin rank management, review and statistics | Yes | Yes | Yes |
| Assistant | Yes | Yes | Yes |
| Profile, password and settings | Yes | Yes | Yes |

## 8. Documentation boundaries and gaps

- Route planning and fare calculation services exist in the backend, and a rank fare endpoint is exposed, but there is no dedicated end-to-end route-planning UI/API flow currently documented as complete.
- The admin UI treats rank creation/editing as an administrator operation, but `TaxiRankController` currently has its rank-write `@PreAuthorize` annotations commented out. Add server-side `ROLE_ADMIN` enforcement before treating that boundary as complete.
- Push notifications, offline-first support, predictive routing, and historical fare estimation remain future improvements listed in the README.
- The diagrams describe runtime behavior and source entities, not an automatically generated database migration. Hibernate currently uses `ddl-auto=update`, while `schema.sql` contains a small repair step for the `taxi_ranks.active` column.
