# Task 3 — Health Checks and Startup Dependencies

**Project:** The EpicBook  
**Author:** Boyi Kenneth Efe  
**Assignment:** DMI Cohort 3 — Capstone Assignment 07

## 1. Objective

The objective of this task was to configure health checks and startup dependencies for the EpicBook Docker Compose stack.

A container being in the running state does not necessarily mean that the application inside it is ready to handle requests.

Health checks allow Docker to monitor whether each service is functioning correctly. Startup dependencies ensure that services wait for the components they depend on to become healthy before starting.

## 2. Services and Health Check Methods

The deployment contains four services: MySQL database, backend, frontend, and reverse proxy.

### 2.1 MySQL Database

The database uses the MySQL `mysqladmin ping` command as its health check.

```yaml
healthcheck:
  test:
    - CMD-SHELL
    - 'mysqladmin ping -h 127.0.0.1 -uroot -p"$$MYSQL_ROOT_PASSWORD" --silent'
  interval: 10s
  timeout: 5s
  retries: 10
  start_period: 30s
```

This checks whether the MySQL server is responding to readiness requests.

- Interval: 10 seconds.
- Timeout: 5 seconds.
- Retries: 10.
- Start period: 30 seconds.

The database must become healthy before the backend starts.

### 2.2 Backend Application

A `/health` endpoint was added to `backend/server.js`.

```javascript
app.get("/health", async (req, res) => {
  try {
    await db.sequelize.authenticate();

    res.status(200).json({
      status: "healthy",
      database: "connected"
    });
  } catch (error) {
    res.status(503).json({
      status: "unhealthy",
      database: "disconnected"
    });
  }
});
```

The endpoint uses Sequelize's `authenticate()` method to verify database connectivity.

- HTTP 200 indicates that the backend can connect to the database.
- HTTP 503 indicates that the database connection check failed.

The backend Docker health check uses Node.js to send an HTTP request to its own health endpoint.

```yaml
healthcheck:
  test:
    - CMD
    - node
    - -e
    - "require('http').get('http://127.0.0.1:8080/health', (r) => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"
  interval: 15s
  timeout: 5s
  retries: 3
  start_period: 30s
```

Node.js is already available in the final backend runtime image, so no additional HTTP client package was required.

### 2.3 Frontend

The frontend uses Nginx to serve static website files.

Its health check uses `wget` to request the homepage from inside the frontend container.

```yaml
healthcheck:
  test:
    - CMD
    - wget
    - --quiet
    - --tries=1
    - --spider
    - http://127.0.0.1/
  interval: 15s
  timeout: 5s
  retries: 3
  start_period: 10s
```

This verifies that Nginx is responding and serving the frontend.

### 2.4 Reverse Proxy

The reverse proxy is the public entry point of the deployment.

Its health check requests the backend `/health` endpoint through the Nginx reverse proxy.

```yaml
healthcheck:
  test:
    - CMD
    - wget
    - --quiet
    - --tries=1
    - --spider
    - http://127.0.0.1/health
  interval: 15s
  timeout: 5s
  retries: 3
  start_period: 10s
```

This verifies that the reverse proxy can successfully route application health requests to the backend.

## 3. Startup Dependencies

Docker Compose uses `condition: service_healthy` to ensure that dependent services wait for their required services to become healthy.

### Backend dependency

```yaml
depends_on:
  database:
    condition: service_healthy
```

The backend waits for MySQL to pass its health check before starting.

### Reverse proxy dependencies

```yaml
depends_on:
  frontend:
    condition: service_healthy
  backend:
    condition: service_healthy
```

The reverse proxy waits until both the frontend and backend are healthy.

The frontend does not depend on another service and can start independently.

## 4. Startup Order

The resulting startup dependency arrangement is:

1. MySQL starts and initializes.
2. MySQL passes its health check.
3. Backend starts after MySQL becomes healthy.
4. Frontend starts independently.
5. Backend and frontend pass their respective health checks.
6. Reverse proxy starts after both services become healthy.

This prevents the reverse proxy and backend from starting before their required services are ready.

## 5. Deployment and Verification

The updated Docker Compose stack was rebuilt and started using:

```bash
docker compose up -d --build
```

Service status was checked using:

```bash
docker compose ps
```

All four services reported healthy:

- Database
- Backend
- Frontend
- Reverse proxy

The public application health endpoint was tested using:

```bash
curl -i http://localhost/health
```

The endpoint returned HTTP 200 with a healthy response and database connection status.

This confirmed that the public request could travel through the reverse proxy to the backend and that the backend could communicate with MySQL.

## 6. Benefits

The health checks and startup dependencies provide several operational benefits:

- Reduce startup failures caused by services starting too early.
- Verify application readiness instead of relying only on container status.
- Detect service failures through Docker health monitoring.
- Improve the reliability of the multi-container deployment.
- Make the deployment easier to monitor and troubleshoot.

## 7. Conclusion

Task 3 successfully introduced health checks and startup dependency conditions into the EpicBook Docker Compose deployment.

All four services became healthy, and the public `/health` endpoint returned HTTP 200.

The deployment now uses application-level readiness checks rather than relying only on basic container startup order.
