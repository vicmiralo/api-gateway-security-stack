# NEWPROJECT — Arquitectura de APIs con WSO2 y Keycloak

Este repositorio contiene varios proyectos que evolucionan progresivamente hacia una arquitectura completa de gestión de APIs con autenticación OAuth2.

---

## Proyectos

### 1. Raíz (`/`)
**Stack:** FastAPI + PostgreSQL + WSO2 API Manager  
**Descripción:** Punto de partida. Backend básico con FastAPI conectado a PostgreSQL, protegido por WSO2 como gateway. Sin autenticación externa — WSO2 usa su propio sistema de tokens interno.

---

### 2. `proyecto-compose-wso2/`
**Stack:** FastAPI + PostgreSQL + WSO2 API Manager  
**Descripción:** Variante del proyecto raíz con configuración de red externa (`wso2-net`). Sirve como base para experimentar con múltiples instancias del backend detrás de WSO2.

---

### 3. `new-keycloak/` ⭐ (proyecto principal)
**Stack:** FastAPI + PostgreSQL + Keycloak 23.0.7 + WSO2 4.3.0 + Token Proxy  
**Descripción:** Integración completa con Keycloak como servidor de identidad externo para WSO2. Incluye:

- **Token Proxy** — servidor Python que intercepta las peticiones de token de WSO2 y elimina el parámetro `scope=default` que Keycloak rechaza
- **Keycloak** como Key Manager externo de WSO2 via Dynamic Client Registration (DCR)
- **FastAPI** con 2 réplicas y endpoints: `/sensor/{tipo}`, `/estado`, `/health`, `/puesto-seguro`
- **Manifiestos de Kubernetes** para despliegue en cualquier cluster
- **Pipeline CI/CD** con GitHub Actions que construye y sube las imágenes a Docker Hub

**Flujo de autenticación:**
```
Cliente → token de Keycloak → WSO2 Gateway (valida token) → FastAPI → PostgreSQL
```

**Imágenes Docker Hub:**
- `vicmiralo/backend-sensores:latest`
- `vicmiralo/token-proxy:latest`

---

### 4. `newp-kuber/`
**Stack:** FastAPI + PostgreSQL + WSO2 distribuido (Control Plane + Gateway)  
**Descripción:** Versión orientada a Kubernetes con WSO2 en modo distribuido — el Control Plane y el Gateway corren como pods separados. Incluye pipeline CI/CD con GitHub Actions y definiciones de API en formato XML para importar en WSO2.

---

## Evolución del proyecto

```
Raíz → proyecto-compose-wso2 → newp-kuber → new-keycloak
(básico)    (multi-instancia)   (kubernetes)  (keycloak + k8s + ci/cd)
```
