# Acceptance report

**Team:** Individual project.  
**Date:** 17/11/2026  
**Run by / reviewer:** Student / self-review  
**Application commit:** `385a101`  
**API/web digests:** Not built yet.  
**Deployment context and configuration commit:** Local Windows laptop, configuration tracked in Git. Latest commit: `17be2ee`.

## 1. Execution conditions

- **Environment:** Windows laptop, project opened in VS Code.
- **Python:** 3.13.17 (the README preparation instructions specify Python 3.12; this version difference remains to be checked).
- **FastAPI:** 0.163.1.
- **Docker:** 29.9.2.
- **Docker Compose:** 5.6.1.
- **PostgreSQL:** 17-alpine, running in Docker.
- **Database:** `campus`.
- **API:** Running locally at `127.0.0.1:8000`.
- **Database state:** PostgreSQL container reported healthy.
- **Test database:** Not created or used yet.
- **Starting data:** CSV files are present in `data/`; ingestion has not yet been implemented.

No passwords, database connection strings or secrets are included in this report.

## 2. Results per requirement

| S2 – API Docker image | Docker available, API Dockerfile valid | `docker build --build-arg APP_VERSION="$env:APP_VERSION" -t campus-api:local ./api` | Image built successfully | Image built successfully; ID `8ec332ede64a`; size 190 MB | Docker build output | passed |
| S2 – Non-root execution | API image built | `docker run --rm --entrypoint id campus-api:local` | UID 10001, not root | UID 10001 (`appuser`) | Terminal output | passed |
| S3 – Web image build | Docker available, web Dockerfile valid | `docker build -t campus-web:local ./web` | Image built successfully | Image ID: `d877ad3ea641` | Docker build output | passed |
| S3 – Frontend files | Web image built | `docker run --rm --entrypoint ls campus-web:local -la /usr/share/nginx/html/` | Frontend HTML, JS and CSS files present | `index.html`, `app.js`, `styles.css` found | Terminal output | passed |
| S3 – Nginx configuration | Web image built | `docker run --rm --entrypoint cat campus-web:local /etc/nginx/conf.d/default.conf` | Port 8080 and API proxy configured | `listen 8080`; `proxy_pass http://api:8000` confirmed | Terminal output | passed |

## 3. Example of how to write a case

The duplicate-upload example in the starter template has not been executed. It must remain a method to run, not an observed result.

**Observed:** Not run.  
**Evidence:** To be added after implementation and testing in S2.

## 4. Deployment and recovery experiments

| Experiment | Observed result | Status |
|---|---|---|
| Compose persistence after recreation | Not tested | not run |
| API Pod reconciliation | Kubernetes not deployed | not run |
| Database failure and recovery | Not tested | not run |
| Cloud deployment | Not deployed | not run |
| Rollback | Not tested | not run |
| Database restore | Not tested | not run |

## 5. Known anomalies

| ID | Minimal reproduction | Expected/observed | Impact | Priority | Fix or workaround | State |
|---|---|---|---|---|---|---|
| A01 | Compare the Python version used with the README instructions | README specifies Python 3.12; local environment uses Python 3.13.17 | Possible compatibility difference | To assess | Verify compatibility during subsequent tests | Open |

## 6. Submission summary

**Completed:**
- Initial project repository created.
- Git initialized and initial commits recorded.
- PostgreSQL started successfully.
- FastAPI started locally.
- Three base API endpoints tested successfully.
- Startup evidence recorded in `proofs/s1-startup.txt`.
- Documentation templates added to the repository.

**Remaining:**
- Complete the business API and ingestion worker in S2.
- Implement and run business tests.
- Test duplicate uploads, validation errors and indicators.
- Validate persistence, Kubernetes, cloud deployment, rollback and restore in the corresponding sessions.

**Current version for review:**
- Application commit: `385a101`
- Documentation commit: `17be2ee`

**Evidence location:** `proofs/`

This report describes the work actually completed as of 17/11/2026. It must be updated after each session with new observations, evidence and commit references.