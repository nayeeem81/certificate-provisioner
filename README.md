# SSL certificate generation and Nginx reverse-proxy configuration

This is a FastAPI microservice that automates SSL certificate generation and Nginx reverse-proxy configuration for custom tenant domains in a multi-tenant Docker setup.

## Core Responsibilities

### Security & Validation: Protects endpoints with an internal API key (X-Internal-Api-Key) and uses strict regex validation (DOMAIN_REGEX) to strip protocols/ports and prevent command or path injection.
### Environment-Aware SSL Generation:
- In development mode, it runs OpenSSL to create a self-signed certificate for local testing (e.g., tenant1.local).
- In production mode, it runs Certbot (webroot challenge) to issue a real Let's Encrypt certificate.
### Dynamic Nginx Routing: Writes an isolated <domain>.conf file into a shared Docker volume (/etc/nginx/conf.d/tenants), redirecting HTTP to HTTPS and forwarding traffic (along with the original Host header) to your upstream .NET application.

## Endpoints:
!) GET /health — Reports service health and active environment mode.
2) POST /provision-tenant — Generates the SSL certificate and creates the Nginx configuration file for a new domain.
3) DELETE /remove-tenant — Deletes a tenant's Nginx configuration file when deprovisioning a domain.
