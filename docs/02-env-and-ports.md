# The EpicBook - Environment Variables and Ports

**Prepared by:** Boyi Kenneth Efe
**Project:** The EpicBook Production Deployment
**Status:** Application discovery

## 1. Application Overview

The EpicBook is a Node.js web application built with Express,
Express Handlebars, Sequelize, and MySQL.

The application serves:
- Server-rendered pages using Handlebars.
- Static files from the public directory.
- Shopping cart API endpoints under /api.

The frontend and API are served by the same Express application.

## 2. Application Components

| Component | Technology | Responsibility |
|---|---|---|
| Reverse proxy | Nginx | Public HTTP entry point |
| Web application | Node.js and Express | Application logic and HTTP requests |
| View engine | Handlebars | Server-rendered pages |
| Static assets | Express static middleware | CSS, JavaScript and images |
| ORM | Sequelize | Database interaction |
| Database driver | mysql2 | MySQL connectivity |
| Database | MySQL | Persistent application data |

## 3. Application Commands

| Purpose | Command |
|---|---|
| Install dependencies | npm install |
| Start application | npm start |
| Application entry point | server.js |
| Default application port | 8080 |

## 4. Existing Environment Variables

| Variable | Purpose | Current behaviour |
|---|---|---|
| NODE_ENV | Selects Sequelize configuration | Defaults to development |
| PORT | Application listening port | Defaults to 8080 |
| JAWSDB_URL | Production database connection URL | Used by production Sequelize configuration |

Note: DB_HOST, DB_PORT, DB_NAME, DB_USER and DB_PASSWORD
are not currently identified as application environment variables.
They may be introduced when adapting the application for Docker.

Never commit real credentials or secret values.

## 5. Database Configuration

Database engine: MySQL
Database name: bookstore
Default MySQL port: 3306
ORM: Sequelize

The development configuration currently uses 127.0.0.1.
This must be changed for a multi-container Docker deployment.

Inside Docker, the application should connect to the MySQL
service using its Docker network service name.

The production configuration currently uses JAWSDB_URL.
This is a URL-based external database connection configuration.

## 6. Database Initialization

The supplied SQL files are:

- db/BuyTheBook_Schema.sql
- db/author_seed.sql
- db/books_seed.sql

The installation guide instructs the operator to create the
bookstore database before running the schema and seed scripts.

The schema defines Author, Book and Cart tables.
The Sequelize models also define Checkout and a Cartbook
many-to-many association.

These definitions must be reconciled and tested during deployment.

## 7. Ports and Network Exposure

| Component | Port | Exposure |
|---|---:|---|
| Nginx | 80 | Public |
| EpicBook application | 8080 | Private |
| MySQL | 3306 | Private |

Only the reverse proxy should accept public web traffic.

The application and database ports must not be directly
published to the public internet.

HTTPS on port 443 may be added when TLS is configured.

## 8. Planned Docker Networks

- edge: connects Nginx to the application.
- backend: connects the application to MySQL.

Network membership:
- Nginx: edge
- EpicBook application: edge and backend
- MySQL: backend only

## 9. Persistent Storage

The planned MySQL container data directory is:

/var/lib/mysql

A named Docker volume will preserve database files when
containers are stopped, removed or recreated.

A separate backup procedure will be documented and tested.
A Docker volume alone is not a backup.

## 10. Health Checks

No dedicated application health endpoint was identified
during initial source inspection.

A health endpoint and database readiness check should be
implemented and tested before production deployment.

## 11. Initial Security Decisions

- Do not publish MySQL port 3306.
- Do not publish application port 8080.
- Restrict SSH access to the operator's IP address.
- Expose HTTP through Nginx.
- Keep credentials outside source control.
- Use a dedicated database user instead of the MySQL root user.
- Implement strict request-origin controls where applicable.

