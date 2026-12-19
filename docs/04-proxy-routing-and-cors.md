# Task 4 — Reverse Proxy Routing and CORS

**Project:** The EpicBook  
**Author:** Boyi Kenneth Efe  
**Technology:** Nginx, Docker, Docker Compose, Node.js and Express

## 1. Objective

The objective of this task was to configure Nginx as a reverse proxy and establish a single entry point for accessing The EpicBook application.

Instead of exposing the frontend, backend and database directly to the host, external requests enter through the reverse proxy, which forwards them to the appropriate internal service.

## 2. Selected Reverse Proxy: Nginx

Nginx was selected as the reverse proxy because it is lightweight, widely used in production environments and supports request routing between multiple backend services.

The reverse proxy runs in its own Docker container using the configuration stored in `proxy/nginx.conf`.

## 3. Request Routing Configuration

The Nginx configuration defines two upstream services:

- `frontend_service`: forwards requests to the frontend container on port 80.
- `backend_service`: forwards requests to the backend container on port 8080.

### Routing rules

| Request path | Destination | Purpose |
|---|---|---|
| `/assets/` | `frontend:80` | Serves CSS, JavaScript and images. |
| `/` | `backend:8080` | Handles application pages. |
| `/api/` | `backend:8080` | Handles API requests. |
| `/health` | `backend:8080` | Checks backend and database readiness. |

The `/` location acts as the default route for application requests not matched by `/assets/`.

### Docker service discovery

The configuration uses Docker Compose service names (`frontend` and `backend`) rather than hardcoded IP addresses.

Docker's internal DNS resolves these service names, allowing containers to communicate without depending on fixed IP addresses.

## 4. Docker Compose Port Exposure

Only the reverse-proxy service publishes a port to the host:

```yaml
reverse-proxy:
  ports:
    - "80:80"
```

The other services use internal container networking:

- Frontend exposes port 80 internally.
- Backend exposes port 8080 internally.
- Database uses port 3306 internally.

The frontend, backend and database do not publish ports directly to the host.

This reduces unnecessary public exposure and ensures application traffic passes through the reverse proxy.

## 5. Same-Origin Routing and CORS

The application is accessed through a single origin:

`http://localhost`

The browser sends application page requests, API requests and static asset requests through the same origin.

Because the browser does not need to communicate directly with a separate frontend or backend origin, cross-origin resource sharing (CORS) configuration is not required for this deployment.

No wildcard CORS policy (`Access-Control-Allow-Origin: *`) was added.

If the frontend and backend were later hosted on different origins, a specific trusted origin would need to be configured rather than allowing every origin.

## 6. Verification and Test Results

The following requests were tested through the reverse proxy.

| Test | Request | Expected result | Observed result |
|---|---|---|---|
| Homepage | `/` | HTTP 200 | HTTP 200 |
| Cart API | `/api/cart` | HTTP 200 | HTTP 200 |
| CSS asset | `/assets/css/style.css` | HTTP 200 | HTTP 200 |
| Image asset | `/assets/img/0.png` | HTTP 200 | HTTP 200 |
| Health endpoint | `/health` | HTTP 200 | HTTP 200 |

The health endpoint returned:

```json
{
  "status": "healthy",
  "database": "connected"
}
```

The CSS request returned `text/css`, while the image request returned `image/png`, confirming that static files were served successfully.

All tests were performed through `http://localhost`, ensuring that requests passed through the published reverse-proxy port.

## 7. Benefits of the Reverse Proxy Architecture

1. **Single entry point:** Clients access the application through one public-facing service.
2. **Reduced exposure:** Internal services do not need direct host port publishing.
3. **Centralised routing:** Nginx directs requests to the appropriate service.
4. **Service discovery:** Docker Compose service names allow internal communication without fixed IP addresses.
5. **Same-origin access:** Application pages, API requests and static assets share one origin, avoiding unnecessary CORS configuration.
6. **Maintainability:** The frontend, backend and database can be managed independently behind the proxy.

## 8. Conclusion

The EpicBook reverse proxy was successfully configured using Nginx.

Application pages, API requests, static assets and the health endpoint were tested through the reverse proxy and returned successful HTTP responses.

The deployment uses a single entry point on port 80, while the frontend, backend and database remain on internal Docker networks.

The local deployment was verified using `http://localhost`. Access through a cloud VM public IP was not part of this verification.

**Author:** Boyi Kenneth Efe
