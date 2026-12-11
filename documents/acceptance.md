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

| Reference ID | Preconditions | Action / command | Expected | Observed | Evidence | Result |
|---|---|---|---|---|---|---|
| S1 – API liveness | API running | GET `/health/live` | HTTP 200, status ok | HTTP 200, status ok | `proofs/s1-startup.txt` | passed |
| S1 – API readiness | API running, PostgreSQL available | GET `/health/ready` | HTTP 200, status ready | HTTP 200, status ready | `proofs/s1-startup.txt` | passed |
| S1 – API version | API running | GET `/api/version` | HTTP 200, version dev | HTTP 200, version dev | `proofs/s1-startup.txt` | passed |
| S1 – PostgreSQL | Database container started | Check Docker Compose status | Container healthy | Container reported healthy | `proofs/s1-startup.txt` | passed |
| US01–US10 – Business requirements | Business implementation required | Not executed | According to the acceptance contract | Not implemented or tested at this stage | To be completed in S2 | not run |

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