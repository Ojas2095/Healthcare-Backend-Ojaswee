# Healthcare Backend System - Flow Diagram

```mermaid
graph TD
    %% Define styles
    classDef user fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px;
    classDef auth fill:#fff3e0,stroke:#ff9800,stroke-width:2px;
    classDef db fill:#e8f5e9,stroke:#4caf50,stroke-width:2px;
    classDef api fill:#f3e5f5,stroke:#9c27b0,stroke-width:2px;

    %% Actors
    Patient((Patient)):::user
    Doctor((Doctor)):::user

    %% Authentication Flow
    subgraph Authentication [Auth Module - NestJS]
        Signup[POST /api/v1/auth/signup]:::api
        Signin[POST /api/v1/auth/signin]:::api
        Signout[POST /api/v1/auth/signout]:::api
        OAuth{Google OAuth / Email}:::auth
        Verify[OTP / Email Verification]:::auth
        RoleCheck{Role Assignment}:::auth
    end

    %% Database Entities
    subgraph Database [PostgreSQL]
        UserDB[(Users / Profiles)]:::db
        AppointmentsDB[(Appointments)]:::db
        SlotsDB[(Time Slots)]:::db
    end

    %% Patient Flow
    Patient -->|Register/Login| OAuth
    OAuth -->|New User| Signup
    OAuth -->|Existing User| Signin
    Signup --> Verify
    Verify --> RoleCheck
    RoleCheck -->|Role: Patient| UserDB
    
    %% Doctor Flow
    Doctor -->|Register with Credentials| OAuth
    RoleCheck -->|Role: Doctor| UserDB

    %% General Actions
    Signin -->|JWT Token| UserDB
    Signout -->|Invalidate Token| UserDB

    %% Future flows (Appointments)
    UserDB -.->|Patient books| AppointmentsDB
    UserDB -.->|Doctor sets availability| SlotsDB
    SlotsDB -.->|Assigned to| AppointmentsDB
```
