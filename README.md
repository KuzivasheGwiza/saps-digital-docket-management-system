# SAPS Digital Docket Management System

[![Repository checks](https://github.com/KuzivasheGwiza/saps-digital-docket-management-system/actions/workflows/ci.yml/badge.svg)](https://github.com/KuzivasheGwiza/saps-digital-docket-management-system/actions/workflows/ci.yml)

SAPS DDMS is a University of Pretoria team capstone developed with Boxfusion. The prototype lets officers register a docket, assign an investigator and follow the case through to a court outcome.

I was the primary full-stack developer for **Administration, User and Docket Management**. One example is the [allocation workflow](SAPS.DDMS.API/Services/IDocketService.cs), which checks the docket status, station, officer eligibility and workload before assigning a case.

[My contribution](#my-contribution) · [Screenshots](#screenshots) · [Case study](docs/CASE_STUDY.md) · [Local setup](docs/SETUP.md)

> This is an academic prototype. It has no official SAPS deployment. Use fictional data for demonstrations.

## Docket walkthrough

[Watch the 30-second tour (MP4)](https://raw.githubusercontent.com/KuzivasheGwiza/saps-digital-docket-management-system/main/docs/media/SAPS-Walkthrough.mp4) · [View individual screens](#screenshots)

Follow the process from setting user permissions to registering an incident and assigning a docket. The tour uses six masked screenshots from the academic prototype.

![Docket workflow from user access to officer allocation](docs/media/SAPS-Walkthrough.gif)

## Overview

Paper files and disconnected systems make it difficult to know who owns a docket, where evidence is stored, which actions were taken, and whether deadlines were met. SAPS DDMS gives authorized personnel a shared operational record with controlled access, validation, audit history, and recovery tools.

The solution contains three projects:

| Project | Purpose | Documentation |
| --- | --- | --- |
| `SAPS.DDMS.Frontend` | Responsive Angular client for operational users | [Frontend README](SAPS.DDMS.Frontend/README.md) |
| `SAPS.DDMS.API` | ASP.NET Core API, business rules, persistence, reporting, and backup/restore | [API README](SAPS.DDMS.API/README.md) |
| `SAPS.DDMS.API.Tests` | Automated backend use-case and contract tests | [Tests README](SAPS.DDMS.API.Tests/README.md) |

## Features

- Secure sign-in, account activation, password reset, optional OTP, lockout, and inactivity timeout
- Role-based workflows for administrators, supervisors, investigators, evidence officers, and other operational users
- Docket registration, allocation, acceptance, reassignment, rejection controls, sensitivity levels, and lifecycle history
- Investigation notes, attachments, linked people, evidence records, and chain-of-custody transfers
- Prosecutor bundles, privacy flags, court outcomes, closure, reopening, and configurable archiving
- Dashboards, calendars, station hierarchy, workload reports, crime trends, status graphs, and PDF exports
- Audited ZIP backup packages with transactional database and managed-upload restore
- Configurable SLA, archive, session, notification, and workload settings

## Screenshots

| Secure sign-in | System Administrator dashboard |
| --- | --- |
| ![SAPS DDMS sign-in screen](docs/images/login.png) | ![System Administrator dashboard](docs/images/admin-dashboard.png) |

| Docket location picker | Docket actions and allocation |
| --- | --- |
| ![Interactive map in the Create New Docket form](docs/images/create-docket-location.png) | ![DSC Supervisor docket actions and allocation](docs/images/docket-management.png) |

| Evidence management | Prosecutor bundles |
| --- | --- |
| ![Investigating Officer evidence management screen](docs/images/evidence-management.png) | ![Prosecutor bundle management and sharing actions](docs/images/prosecutor-bundle.png) |

| User management | Station hierarchy |
| --- | --- |
| ![System Administrator user management screen](docs/images/user-management.png) | ![Province, city and station hierarchy](docs/images/station-hierarchy.png) |

The [frontend screenshot gallery](SAPS.DDMS.Frontend/README.md#screenshot-gallery) shows the docket creation process and person management. The screenshots show the prototype with names, personnel identifiers and contact details masked.

## Technologies

| Layer | Technologies |
| --- | --- |
| Frontend | Angular 21, TypeScript, Angular Material/CDK, Bootstrap, Chart.js, Leaflet, RxJS |
| Backend | C#, ASP.NET Core 8 Web API, Entity Framework Core 8 |
| Database | Microsoft SQL Server |
| Authentication | JWT, BCrypt password hashing, role and permission policies |
| Reports | QuestPDF, ScottPlot |
| Testing | xUnit, Vitest, Angular testing utilities, EF Core InMemory |
| Deployment | Docker Compose, Nginx, environment-based configuration |

## My contribution

I implemented the following three subsystems in Angular and ASP.NET Core, using Entity Framework Core and SQL Server.

| Subsystem | My implementation scope | Documented use cases |
| --- | --- | ---: |
| Administration | User account creation, viewing and updates; account deactivation, reactivation, suspension and unlocking; administrative FAQ workflows | 10 |
| User | Login, password creation/change/recovery, user profile, feedback, logout and FAQ access | 8 |
| Docket Management | Docket creation, retrieval, updates, archival, allocation and allocation review | 6 |

The team specification covers **24 use cases** across these subsystems. I used Swagger UI to test API responses manually. The wider team project also includes reporting, evidence management and automated test suites.

For the business problem, scope and evidence, see the [project case study](docs/CASE_STUDY.md), [use-case map](docs/FEATURE_SCOPE.md) and [safe demo walkthrough](docs/DEMO_PLAN.md).

## Setup

### Prerequisites

- Git
- .NET 8 SDK
- Node.js 20 or later with npm
- SQL Server 2019 or later, including SQL Server Express

### Install dependencies

```powershell
git clone https://github.com/KuzivasheGwiza/saps-digital-docket-management-system.git SAPS-DDMS
cd SAPS-DDMS
dotnet tool restore
dotnet restore SAPS-DDMS.sln
cd SAPS.DDMS.Frontend
npm ci
cd ..
```

### Configure the database and secrets

Committed configuration contains no credentials. Store development values in .NET user secrets:

```powershell
$connection = 'Server=.\SQLEXPRESS;Database=SAPS.DDMS;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=True'
$jwtKey = [Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(48))

dotnet user-secrets set 'ConnectionStrings:DefaultConnection' $connection --project SAPS.DDMS.API
dotnet user-secrets set 'JwtSettings:SecretKey' $jwtKey --project SAPS.DDMS.API
dotnet ef database update --project SAPS.DDMS.API --startup-project SAPS.DDMS.API
```

See the [complete setup guide](docs/SETUP.md) for SQL authentication and troubleshooting.

### Run the application

Start the API:

```powershell
dotnet run --project SAPS.DDMS.API
```

Start the frontend in another terminal:

```powershell
cd SAPS.DDMS.Frontend
npm start
```

Open `http://localhost:4200`.

## Verification

```powershell
dotnet test SAPS.DDMS.API.Tests --configuration Release
cd SAPS.DDMS.Frontend
npm test -- --watch=false
npm run build
npm audit
```

The [CI workflow](.github/workflows/ci.yml) builds the API and Angular application and runs the backend and frontend tests. The [validation tests](SAPS.DDMS.API.Tests/UseCaseTests/ServerValidationTests.cs) cover identifier masking for empty, short and full-length values. A separate CI job builds both Docker images and checks the compiled entry points without publishing images or connecting to a case database.

## Deployment and data safety

Use `.env.production.example` with [the deployment guide](docs/DEPLOYMENT_GUIDE.md). Never commit databases, backup packages, uploaded evidence, user exports, access tokens, or real operational information. Review [production readiness](docs/PRODUCTION_READINESS.md) before any live deployment.
