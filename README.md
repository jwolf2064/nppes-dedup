# CMS NPPES Duplicate Credential Prevention System

## Architecture Overview

```
┌─────────────────────┐     ┌──────────────────────┐     ┌─────────────────────────────┐
│   Angular Frontend  │────▶│  Spring Boot API GW   │────▶│  NestJS Microservice (AWS)  │
│   (Port 4200)       │     │  (Port 8080)           │     │  (Port 3000)                │
└─────────────────────┘     └──────────────────────┘     └────────────┬────────────────┘
                                                                       │
                                                          ┌────────────▼──────────────┐
                                                          │  AWS DynamoDB             │
                                                          │  (ProviderCredentials)    │
                                                          └────────────┬──────────────┘
                                                                       │
                                                          ┌────────────▼──────────────┐
                                                          │  AWS S3                   │
                                                          │  (Credential Documents)   │
                                                          └───────────────────────────┘
```

## Modules

| Module | Tech | Purpose |
|--------|------|---------|
| `angular-frontend` | Angular 17 | Provider-facing UI for credential submission & lookup |
| `spring-boot-api` | Spring Boot 3.x | API Gateway, validation orchestration, audit logging |
| `nestjs-aws` | NestJS + AWS SDK v3 | DynamoDB/S3 persistence, duplicate detection logic |

## Quick Start

### Prerequisites
- Node.js 20+, Java 21+, AWS CLI configured
- DynamoDB table: `nppes-provider-credentials`
- S3 bucket: `nppes-credential-documents`

### 1. NestJS AWS Service
```bash
cd nestjs-aws && npm install && npm run start:dev
```

### 2. Spring Boot API
```bash
cd spring-boot-api && ./mvnw spring-boot:run
```

### 3. Angular Frontend
```bash
cd angular-frontend && npm install && ng serve
```

## DynamoDB Table Schema

**Table:** `nppes-provider-credentials`
- **PK:** `NPI` (String) — National Provider Identifier
- **SK:** `CRED#<credentialType>#<credentialNumber>` (String)
- **GSI1:** `credentialNumber-index` on `credentialNumber` (for duplicate detection)
- **GSI2:** `licenseState-index` on `licenseState + credentialType`

## Duplicate Detection Logic
1. On submission, NestJS queries GSI1 by `credentialNumber`
2. If a match exists with a **different** NPI → duplicate flagged, 409 returned
3. If same NPI → idempotent update allowed
4. Spring Boot logs all duplicate attempts to CloudWatch audit trail
