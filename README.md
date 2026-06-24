# Open Lab Reservation System

An open laboratory online reservation management system built on the [RuoYi-Vue](https://gitee.com/y_project/RuoYi-Vue) full-stack framework.

## Overview

This system enables universities and institutions to manage laboratory resources, publish schedules, handle reservation requests, and process approval workflows. It supports four core business modules:

| Module | Description |
|--------|-------------|
| **M1 — Lab Management** | Browse, search, add, update, and remove laboratory resources |
| **M2 — Schedule Publishing** | Publish available time slots for labs on specific dates |
| **M3 — Reservation** | Students submit reservation requests for published time slots |
| **M4 — Review & Approval** | Administrators review and approve/reject reservation requests |

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **Backend** | Spring Boot + MyBatis + Maven | 2.5.15 |
| **Frontend** | Vue 3 + Element Plus + Vite | 3.4.0 / 2.4.3 / 5.0.4 |
| **Database** | MySQL | 8.0+ |
| **Cache** | Redis | 6.x+ |
| **Security** | Spring Security + JWT | 5.7.12 / jjwt 0.9.1 |
| **Connection Pool** | Druid | 1.2.23 |
| **JDK** | Amazon Corretto / OpenJDK | 21 (target 1.8) |

## Project Structure

```
open-lab-reservation-system/
├── back/labs/                     # Spring Boot backend (Maven multi-module)
│   ├── labs-admin/                #   Main application module (controllers, config, entry point)
│   ├── labs-common/               #   Shared utilities, annotations, enums, exceptions, filters
│   ├── labs-framework/            #   Framework layer (security, AOP, datasource, interceptors)
│   ├── labs-system/               #   System management (users, roles, menus, departments, logs)
│   ├── labs-management/           #   Business logic (labs, schedules, reservations)
│   └── sql/                       #   Database initialization scripts
├── front/RuoYi-Vue3/              # Vue 3 frontend (Vite-based SPA)
│   └── src/
│       ├── api/                   #   API request modules (13 modules)
│       ├── views/                 #   Page components (12 view groups)
│       ├── router/                #   Route configuration
│       ├── store/                 #   Pinia state management
│       ├── components/            #   Shared UI components (21 components)
│       └── utils/                 #   Utility functions (request, auth, etc.)
├── .gitignore
├── LICENSE                        # MIT
└── README.md
```

## Quick Start

### Prerequisites

- JDK 21+
- Maven 3.6+
- Node.js 16+ / pnpm
- MySQL 8.0+
- Redis 6.x+

### Backend

```bash
# 1. Create the database
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS open_lab_reservation DEFAULT CHARACTER SET utf8mb4;"

# 2. Import schema and seed data
mysql -u root -p open_lab_reservation < back/labs/sql/ry_20250417.sql

# 3. Configure database connection
#    Edit back/labs/labs-admin/src/main/resources/application-druid.yml
#    Set your MySQL username and password in the datasource section

# 4. Build and run
cd back/labs
mvn clean package -DskipTests
java -jar labs-admin/target/labs-admin.jar
```

The backend starts on **http://localhost:8080**.

### Frontend

```bash
cd front/RuoYi-Vue3

# Install dependencies
pnpm install

# Start dev server
pnpm dev
```

The frontend starts on **http://localhost:81** and proxies API requests to the backend.

### Login

- **Username:** `admin`
- **Password:** `admin123`

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details. Based on [RuoYi-Vue](https://gitee.com/y_project/RuoYi-Vue) (MIT).
