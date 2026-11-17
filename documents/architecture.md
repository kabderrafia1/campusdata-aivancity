# Design file - team to fill in

**Members:** to fill in. **File version / commit:** to fill in.
**Review date:** to fill in. **Reviewer:** to fill in.

This template is filled in from S1 and then evolves with the decisions actually made.
Replace the instructions with your answers; keep the useful limits.
Do not copy the whole assignment: explain how it applies to your work.



## 1. Need and users

1. **User:** The CampusData application is used by the campus data team responsible for monitoring air quality in different campus rooms.
2. **Problem:** Air-quality sensors generate CSV files containing CO₂, temperature and humidity measurements, but manually copying these files into spreadsheets causes errors and duplicate records.
3. **Main action:** Users can create datasets, upload CSV files, review rejected measurements and view air-quality indicators for each room.
4. **Data to keep:** The application stores datasets, uploaded files, processing results, valid measurements and rejection information.
5. **Project limits:** The project uses fictitious data and does not include user authentication, artificial intelligence or real-time sensor monitoring.

- Observed problem: Manual spreadsheet entry can introduce errors and duplicate measurements.
- **Expected result** for the client: A reliable way to import, validate and analyse campus air-quality measurements.
- Mandatory scope kept: US01 to US10, including dataset management, CSV ingestion, rejection reporting, duplicate prevention, indicators and retry.
- Exclusions and possible extensions: No login, no AI and no real-time monitoring. Authentication and live sensor integration could be future extensions.

**Dataset ownership:** The declared owner is informational and is not an authenticated user account.

### Demo scenario

1. Open the CampusData application.
2. Create a dataset named `Campus Building A`.
3. Upload `room-measurements-2026-10-05.csv`.
4. Wait until the upload status becomes `succeeded`.
5. View the air-quality indicators for each room.
6. Upload the same file again and verify that no duplicate measurements are inserted.

**Error case:** Try creating another dataset with the same name. The API must refuse the request with HTTP 409 Conflict, and the existing dataset must remain unchanged.



## 2. Backlog and acceptance criteria

**Project owner:** Solo student (all development, testing and documentation tasks).

Priority levels: P1 = essential, P2 = important.

| ID | As a… I want… so that… | Priority | Given / When / Then | Owner | Test/evidence |
|---|---|---|---|---|---|
| US01 | Data team member, I want to create a dataset so that I can organise measurements. | P1 | Given a valid new name, when I create a dataset, then it appears in the list. Given an existing name, when I create it again, then the API returns 409. | Solo student | Creation test; duplicate-name test |
| US02 | Data team member, I want to list and open datasets so that I can access their measurements. | P1 | Given existing datasets, when I request the list, then each dataset shows its measurement count. Given an unknown ID, when I open it, then the API returns 404. | Solo student | List test; unknown-ID test |
| US03 | Data team member, I want to delete a dataset so that I can remove its data. | P1 | Given an existing dataset, when I confirm deletion, then the dataset and its measurements are deleted. If I cancel, then no deletion request is sent. | Solo student | Deletion test; cancellation test |
| US04 | Data team member, I want to upload a CSV file so that its measurements can be processed. | P1 | Given an existing dataset and a valid upload request, when I send a CSV file, then the API returns 202 and creates an ingestion with status pending. | Solo student | Upload API test; pending status evidence |
| US05 | Data team member, I want to see upload processing results so that I know whether the file was processed successfully. | P1 | Given a pending upload, when the worker processes it, then its status becomes succeeded or failed and the result is available. | Solo student | Worker test; status evidence |
| US06 | Data team member, I want to see rejected CSV lines and their reasons so that I can identify data-quality problems. | P1 | Given a CSV containing invalid lines, when the worker processes it, then rejected lines are counted and their reasons are displayed. | Solo student | Rejection report test |
| US07 | Data team member, I want to upload a file again without creating duplicates so that measurements remain unique. | P1 | Given a dataset containing 63 measurements from the reference file, when I upload that file again, then the upload succeeds with 0 accepted and 63 duplicates, and the dataset still contains 63 measurements. | Solo student | Duplicate upload test |
| US08 | Data team member, I want to view indicators per room and period so that I can analyse air quality. | P1 | Given stored measurements, when I filter by room and period, then the application displays the average, minimum and maximum CO2, as well as the temperature and humidity indicators. | Solo student | Indicators and filter tests |
| US09 | Data team member, I want to retry a failed upload so that I can process it again. | P2 | Given an upload with status failed, when I retry it, then it returns to pending. Given an upload that is not failed, when I retry it, then the API returns 409. | Solo student | Retry test; refused retry test |
| US10 | Data team member, I want data to remain available after a restart so that I do not lose my measurements. | P1 | Given stored datasets and measurements, when the application is restarted, then the previously stored data remains available. | Solo student | Restart and persistence test |

### Additional negative acceptance criteria

| Case | Given / When / Then | Expected result |
|---|---|---|
| Duplicate dataset | Given a dataset name already in use, when I create another dataset with that name, then the API returns 409. | No second dataset is created. |
| Empty file | Given an empty CSV file, when I upload it, then the worker rejects the file. | Upload becomes failed; no measurements are inserted. |
| Invalid header | Given a CSV with an incorrect header, when the worker processes it, then the upload becomes failed with the message Invalid header. | 0 measurements inserted. |
| Invalid retry | Given an upload that is not in failed status, when I request a retry, then the API returns 409. | Upload status remains unchanged. |

### Development, validation and documentation tasks

For each user story, the work is divided into three activities:

- **Building:** Implement the required API, worker, database or interface functionality.
- **Validation:** Write and execute tests to verify the positive and negative acceptance criteria.
- **Documentation:** Record the implementation, observed results and evidence in the project documents and `proofs/`.

A user story is considered complete only after its functionality has been tested, its result observed and its evidence documented.

**Work organisation:** The project is completed individually. The student is responsible for implementation, validation, documentation and self-review. Instructor feedback will be recorded when available.



## 3. Mockups and interactions

### Screen 1 – Dataset list and creation

**Purpose:** Allow the data team to create datasets and access existing datasets.

#### Main screen

```text
+------------------------------------------------------+
|                  CAMPUSDATA                          |
|           Campus Air Quality Monitoring              |
+------------------------------------------------------+
| DATASETS                                             |
|                                                      |
| Create a new dataset                                 |
| Dataset name: [ Campus Building A             ]      |
| Owner:        [ Data Team                     ]      |
|                                                      |
|                    [ Create dataset ]               |
|                                                      |
|------------------------------------------------------|
| Existing datasets                                    |
|                                                      |
| Campus Building A                                    |
| Measurements: 63          [ Open ] [ Delete ]        |
|                                                      |
| Campus Building B                                    |
| Measurements: 120         [ Open ] [ Delete ]        |
+------------------------------------------------------+
```

#### Four interface states

**1. Loading state**
- Display a loading indicator while datasets are retrieved.
- Disable actions until loading finishes.
- Message: "Loading datasets..."

**2. Empty state**
- No datasets exist.
- Message: "No datasets yet. Create your first dataset."
- Keep the creation form visible.

**3. Success state**
- Display the list of existing datasets.
- Show each dataset name and measurement count.
- Display an Open and Delete button.

**4. Error state**
- If dataset creation fails, display the error message.
- Example: "A dataset with this name already exists (409 Conflict)."
- Keep the entered name and owner filled in so the user can correct the problem.
- Do not create a duplicate dataset.

#### Delete confirmation

Before deleting a dataset, display:

```text
Are you sure you want to delete
"Campus Building A"?

This action will also delete all
associated measurements.

       [ Cancel ]   [ Confirm delete ]
```

- Cancel: close the confirmation without sending a deletion request.
- Confirm delete: send the deletion request and remove the dataset and its measurements after success.

### Screen 2 – Dataset details, uploads and indicators

**Purpose:** Allow the data team to upload CSV files, monitor processing and analyse measurements.

#### Main screen

```text
+------------------------------------------------------+
| CAMPUSDATA                         [ Back to datasets]|
+------------------------------------------------------+
| DATASET: Campus Building A                           |
|                                                      |
| Upload measurements                                  |
| CSV file: [ Choose file ]                            |
|                                                      |
|                   [ Upload CSV ]                     |
|                                                      |
|------------------------------------------------------|
| UPLOAD HISTORY                                        |
|                                                      |
| File                         Status                  |
| room-measurements.csv        succeeded               |
|                               63 accepted             |
|                               0 rejected              |
|                               0 duplicates            |
|                                                      |
| measurements-with-errors.csv succeeded              |
|                               4 accepted              |
|                               7 rejected              |
|                               1 duplicate             |
|                               [ View rejected lines ] |
|                                                      |
| invalid-header.csv           failed                  |
|                               Invalid header          |
|                               0 measurements          |
|                                                      |
|------------------------------------------------------|
| AIR QUALITY INDICATORS                                |
|                                                      |
| Room:   [ All rooms v ]                              |
| Period: [ Start date ] - [ End date ]                |
|                                                      |
| CO2 (ppm)                                             |
| Average: 650     Minimum: 420     Maximum: 1100      |
|                                                      |
| Temperature (°C)                                     |
| Average: 22.5    Minimum: 19      Maximum: 26        |
|                                                      |
| Humidity (%)                                         |
| Average: 48      Minimum: 35      Maximum: 65        |
|                                                      |
+------------------------------------------------------+
```

Note: Indicator values are illustrative mockup values, not actual measurements from the test files.

#### Four interface states

**1. Loading state**
- Display a loading indicator while dataset details and indicators are retrieved.
- Message: "Loading dataset information..."

**2. Empty state**
- The dataset contains no uploads or measurements.
- Message: "No measurements available. Upload a CSV file to get started."

**3. Success state**
- Display upload history and processing results.
- Show accepted, rejected and duplicate counts.
- Display indicators calculated from valid measurements.
- Allow filtering by room and period.

**4. Error state**
- If the CSV header is invalid, show: "Upload failed: Invalid header."
- If the file is too large, show: "File too large (413)."
- If the file format is unsupported, show: "Unsupported file type (415)."
- Preserve the upload history and existing measurements.
- Allow retry only when the upload status is failed.

#### Upload status messages

| Status | Message displayed |
|---|---|
| pending | File received. Processing in progress... |
| succeeded | Processing completed successfully. |
| failed | Processing failed. See the error details. |

#### Rejected lines

When the user clicks View rejected lines, display:

- CSV line number.
- Rejected value or line information.
- Reason for rejection.

Example:

```text
Rejected lines

Line 3: Invalid CO2 value.
Line 5: Invalid temperature.
Line 8: Missing room name.
```

#### Keyboard navigation

The user must be able to navigate the interface using the keyboard:

1. Tab to the dataset name field.
2. Enter the dataset name.
3. Tab to the owner field.
4. Enter the owner.
5. Tab to Create dataset and press Enter.
6. Navigate to Open or Delete using Tab.
7. In the dataset screen, navigate to the CSV file selector and Upload CSV button.
8. Navigate through filters and upload history.

All fields and buttons must have clear labels and visible keyboard focus.

#### Interaction rules

- Prevent accidental double submission when creating a dataset or uploading a file.
- Display clear success and error messages.
- Keep entered information when a request fails, whenever possible.
- Ask for confirmation before deleting a dataset.
- Cancelling deletion must not send a DELETE request.
- Display dataset names as plain text, never as executable HTML or JavaScript.
- Show pending status immediately after a successful upload response (HTTP 202).



## 4. Architecture and flows

### 4.1 Component architecture

The application consists of four components: web, api, worker and db.

```mermaid
flowchart TB
    B["Browser"]
    W["WEB - Nginx :8080"]
    A["API - FastAPI :8000"]
    WK["WORKER - Python (no port)"]
    DB[("DB - PostgreSQL :5432")]

    B -->|"HTTP :8080"| W
    W -->|"/api requests"| A
    A -->|"SQL :5432"| DB
    WK -->|"Reads pending uploads / SQL :5432"| DB
    DB -->|"Upload results and measurements"| A
    DB -->|"Pending CSV files"| WK
```

**Network rules:**
- Only the web component is accessible from the browser.
- The API is internal in Compose and Kubernetes.
- PostgreSQL is internal and listens on port 5432.
- The worker has no exposed port.
- Nginx forwards API requests to FastAPI.
- The API and worker communicate with PostgreSQL.

### 4.2 CSV upload sequence

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Web as Web - Nginx
    participant API as API - FastAPI
    participant DB as PostgreSQL
    participant Worker

    User->>Browser: Select CSV file
    Browser->>Web: Upload CSV
    Web->>API: Forward upload request
    API->>DB: Save ingestion with pending status
    DB-->>API: Ingestion ID
    API-->>Web: HTTP 202 Accepted
    Web-->>Browser: Upload received
    Browser-->>User: Display pending status

    Worker->>DB: Find pending upload
    DB-->>Worker: CSV file and ingestion
    Worker->>Worker: Validate CSV header and lines
    Worker->>DB: Save accepted measurements and rejection details
    Worker->>DB: Update ingestion status and counters
    DB-->>Worker: Processing committed

    Browser->>Web: Request upload result
    Web->>API: GET ingestion
    API->>DB: Read processing result
    DB-->>API: Status and counters
    API-->>Web: HTTP 200
    Web-->>Browser: Display processing report
    Browser-->>User: Show accepted, rejected and duplicate lines
```

### 4.3 Refused operation and rollback

Example: creating a dataset with a name that already exists.

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant API
    participant DB as PostgreSQL

    User->>Browser: Create existing dataset name
    Browser->>API: POST /api/datasets
    API->>DB: BEGIN transaction
    API->>DB: INSERT dataset
    DB-->>API: UNIQUE constraint violation
    API->>DB: ROLLBACK transaction
    API-->>Browser: HTTP 409 Conflict
    Browser-->>User: Display duplicate-name error
```

**Rollback location:** The API transaction is rolled back after PostgreSQL rejects the duplicate name. No additional dataset is created, and the existing dataset remains unchanged.

### 4.4 Deployment architecture

#### Environment 1: Laptop (S1-S2)

```mermaid
flowchart TB
    subgraph LAPTOP["Your laptop"]
        API["FastAPI :8000"]
        WEB["Web interface :8080 (development proxy)"]
        subgraph DOCKER["Docker"]
            DB[("PostgreSQL :5432")]
            VOL[("devpgdata volume")]
        end
        API --> DB
        WEB --> API
        DB --- VOL
    end
    B["Browser"] --> WEB
    B -->|"Direct API tests"| API
```

The API runs directly on the laptop. PostgreSQL runs in Docker. The development web proxy is available for interface testing. The API is accessed directly at port 8000 for the Session 1 health checks.

#### Environment 2: Docker Compose (S3)

```mermaid
flowchart TB
    B["Browser"]
    subgraph COMPOSE["Docker Compose - campusdata network"]
        W["web :8080"]
        A["api :8000"]
        WK["worker - no port"]
        DB[("db :5432")]
        VOL[("pgdata volume")]
        W --> A
        A --> DB
        WK --> DB
        DB --- VOL
    end
    B -->|"127.0.0.1:8080"| W
```

All four components run in containers. Only port 8080 is published on the laptop loopback. PostgreSQL data is stored in the named volume pgdata.

#### Environment 3: Local Kubernetes (S4)

```mermaid
flowchart TB
    B["Browser"]
    subgraph K3D["Laptop - k3d cluster"]
        subgraph NS["Namespace: campusdata"]
            I["Ingress - Traefik"]
            W["web Service :8080"]
            A["api Service :8000"]
            WK["Worker CronJob"]
            DB["db Service :5432"]
            PVC[("PVC: pgdata - 1Gi")]
            I --> W
            W --> A
            A --> DB
            WK --> DB
            DB --- PVC
        end
    end
    B -->|"127.0.0.1:8081"| I
```

Kubernetes manages the application using Deployments, Services, an Ingress, a CronJob and persistent storage. The database uses one replica and a PersistentVolumeClaim.

#### Environment 4: AWS cloud (S5-S6)

```mermaid
flowchart TB
    B["Browser on laptop"]
    T["SSH tunnel - localhost:8082"]
    subgraph AWS["AWS virtual machine"]
        subgraph K3S["K3s Kubernetes cluster"]
            I["Traefik Ingress"]
            W["web :8080"]
            A["api :8000"]
            WK["Worker CronJob"]
            DB["db :5432"]
            PVC[("Persistent storage")]
            I --> W
            W --> A
            A --> DB
            WK --> DB
            DB --- PVC
        end
    end
    B --> T
    T --> I
```

The application runs on an AWS virtual machine using K3s. The browser accesses it through an SSH tunnel at http://127.0.0.1:8082. Only the web entry point is exposed through the tunnel; the database and API remain internal.

### 4.5 Environment comparison

| Context | User entry point | API access | Database access from API | Storage location |
|---|---|---|---|---|
| Development | localhost:8080 (web) or localhost:8000 (direct API tests) | localhost:8000 | 127.0.0.1:5432 | Docker volume devpgdata |
| Compose | localhost:8080 | Internal api:8000 | db:5432 | Named volume pgdata |
| k3d | localhost:8081 | Internal Service api:8000 | db:5432 | PVC pgdata |
| AWS/K3s | localhost:8082 through SSH tunnel | Internal Service api:8000 | db:5432 | Persistent storage on AWS VM |

### 4.6 Technical decisions

**Decision 1 – PostgreSQL everywhere**

We use PostgreSQL in development, Docker Compose, Kubernetes and AWS. Pending uploads are stored in the database as well as datasets and measurements. This avoids changing database technology between environments and provides a consistent persistence model.

**Decision 2 – Separate worker**

CSV processing is performed by a separate worker instead of inside the HTTP request. The API saves the uploaded file and returns HTTP 202 immediately. The worker processes pending uploads independently, keeping HTTP requests short and separating responsibilities.

**Decision 3 – Database uniqueness constraint**

We use UNIQUE (dataset_id, room, measured_at) to prevent duplicate measurements in the same dataset. PostgreSQL enforces this rule even if multiple uploads are processed concurrently, making ingestion idempotent.

### 4.7 Network and storage security

- The browser accesses only the web entry point.
- API and database ports are not publicly exposed.
- The worker has no network entry point for browser requests.
- PostgreSQL data is stored on persistent storage.
- Secrets are supplied through environment variables or Kubernetes Secrets, never committed to Git.
- The AWS application is accessed through an SSH tunnel rather than exposing the database or API to the Internet.



## 5. Data and contract

### 5.1 Database model

CampusData uses PostgreSQL with three tables: datasets, ingestions and measurements.

A dataset can contain multiple uploads and multiple measurements. Each ingestion belongs to one dataset and can produce multiple measurements. Each measurement belongs to one dataset and one ingestion.

#### Table 1: datasets

| Column | SQL type | Required | Constraints / Default |
|---|---|---|---|
| id | UUID | Yes | Primary key, generated by server (UUID v4) |
| name | VARCHAR(120) | Yes | Unique, 3 to 120 characters, spaces trimmed |
| description | TEXT | No | Maximum 2,000 characters, default NULL |
| owner | VARCHAR(60) | Yes | 2 to 60 characters, default 'Team' |
| created_at | TIMESTAMPTZ | Yes | Generated by server in UTC, immutable |

The measurement_count is calculated from the measurements table and is not stored.

#### Table 2: ingestions

| Column | SQL type | Required | Constraints / Default |
|---|---|---|---|
| id | UUID | Yes | Primary key, generated by server (UUID v4) |
| dataset_id | UUID | Yes | Foreign key to datasets.id, ON DELETE CASCADE |
| filename | VARCHAR(255) | Yes | 1 to 255 characters, no slash or backslash |
| status | VARCHAR(10) | Yes | pending, running, succeeded or failed; default pending |
| content | BYTEA | Yes | Original file bytes, maximum 1 MiB |
| rows_total | INTEGER | No | NULL until processed |
| rows_accepted | INTEGER | No | NULL until processed |
| rows_rejected | INTEGER | No | NULL until processed |
| rows_duplicate | INTEGER | No | NULL until processed |
| errors | JSONB | Yes | Maximum 20 error details, default [] |
| error_message | TEXT | No | Default NULL |
| created_at | TIMESTAMPTZ | Yes | Generated by server |
| started_at | TIMESTAMPTZ | No | Set by worker, default NULL |
| finished_at | TIMESTAMPTZ | No | Set by worker, default NULL |

For successful uploads:
rows_total = rows_accepted + rows_rejected + rows_duplicate.

#### Table 3: measurements

| Column | SQL type | Required | Constraints / Default |
|---|---|---|---|
| id | BIGINT IDENTITY | Yes | Primary key |
| dataset_id | UUID | Yes | Foreign key to datasets.id, ON DELETE CASCADE |
| ingestion_id | UUID | Yes | Foreign key to ingestions.id, ON DELETE CASCADE |
| room | VARCHAR(30) | Yes | 1 to 30 characters |
| measured_at | TIMESTAMPTZ | Yes | Measurement timestamp |
| co2_ppm | INTEGER | Yes | CHECK between 250 and 10000 |
| temperature_c | NUMERIC(4,1) | Yes | CHECK between -30 and 60 |
| humidity_pct | NUMERIC(4,1) | Yes | CHECK between 0 and 100 |

### 5.2 Important database constraints

- Primary keys uniquely identify each record.
- Foreign keys maintain relationships between tables.
- ON DELETE CASCADE removes associated uploads and measurements when a dataset is deleted.
- UNIQUE (dataset_id, room, measured_at) prevents duplicate measurements.
- An index on ingestions(status, created_at) helps the worker find pending uploads.
- SQL CHECK constraints protect sensor values even when data is inserted outside the API.

### 5.3 Valid and invalid sensor examples

| Field | Valid value | Invalid value | Reason |
|---|---|---|---|
| co2_ppm | 712 | 150 | Below minimum 250 |
| temperature_c | 20.8 | 75 | Above maximum 60 |
| humidity_pct | 46.3 | 120 | Above maximum 100 |

### 5.4 Handling invalid data

Three situations must be distinguished:

1. Invalid line: the line is rejected and counted, but processing continues.
2. Invalid file: an incorrect CSV header causes the entire upload to fail, with no measurements inserted.
3. Duplicate: a valid measurement that already exists is skipped and counted as a duplicate, not as an error.

### 5.5 UUIDs and timestamps

- UUIDs are generated by the server when datasets and ingestions are created.
- Measurement IDs are generated by PostgreSQL using BIGINT IDENTITY.
- Timestamps are stored using TIMESTAMPTZ in UTC.
- created_at is generated by the server.
- started_at and finished_at are managed by the worker.
- A retry resets the processing timestamps and counters.

### 5.6 HTTP API contract

All business responses use JSON, except DELETE, which returns HTTP 204 with an empty body.

The API exposes its routes under the `/api` prefix.

#### API endpoints

| Method | Route | Input | Success response | Possible errors |
|---|---|---|---|---|
| GET | /api/datasets | None | 200: list of datasets | 503 |
| POST | /api/datasets | DatasetCreate (JSON) | 201: created dataset | 409, 422, 503 |
| GET | /api/datasets/{id} | Dataset UUID | 200: dataset details | 404, 422, 503 |
| DELETE | /api/datasets/{id} | Dataset UUID | 204: empty response | 404, 422, 503 |
| POST | /api/datasets/{id}/ingestions?filename=... | CSV body (text/csv) | 202: pending upload | 404, 413, 415, 422, 503 |
| GET | /api/datasets/{id}/ingestions | Optional status | 200: upload list | 404, 422, 503 |
| GET | /api/ingestions/{id} | Ingestion UUID | 200: upload details | 404, 422, 503 |
| POST | /api/ingestions/{id}/retry | None | 200: pending upload | 404, 409, 422, 503 |
| GET | /api/datasets/{id}/stats | Optional room, from, to | 200: room indicators | 404, 422, 503 |
| GET | /api/version | None | 200: application version | No database access |
| GET | /health/live | None | 200: API is running | No database dependency |
| GET | /health/ready | None | 200: database ready | 503 |

#### Example 1: Create a dataset

Request:

POST /api/datasets

Content-Type: application/json

{
  "name": "Air quality - building A",
  "owner": "Team A"
}

Expected response: 201 Created

Response contains:
- id: generated UUID
- name: Air quality - building A
- description: null
- owner: Team A
- created_at: UTC timestamp
- measurement_count: 0

#### Example 2: Upload a CSV file

Request:

POST /api/datasets/{id}/ingestions?filename=measurements-with-errors.csv

Content-Type: text/csv

Body: CSV file content.

Expected response: 202 Accepted

The API stores the original CSV file in PostgreSQL, creates an ingestion with status pending and returns a Location header pointing to the upload resource.

The worker processes the file afterwards.

#### Example 3: Read a processed upload

Request:

GET /api/ingestions/{id}

Expected response: 200 OK

For measurements-with-errors.csv uploaded into an empty dataset:

{
  "status": "succeeded",
  "rows_total": 12,
  "rows_accepted": 4,
  "rows_rejected": 7,
  "rows_duplicate": 1,
  "errors": [
    {"line": 5, "reason": "Invalid co2_ppm"},
    {"line": 6, "reason": "Invalid humidity_pct"},
    {"line": 7, "reason": "Invalid measured_at"},
    {"line": 8, "reason": "Invalid room"},
    {"line": 9, "reason": "measured_at in the future"},
    {"line": 10, "reason": "Invalid temperature_c"},
    {"line": 12, "reason": "Expected 5 columns"}
  ],
  "error_message": null
}

#### Example 4: Retry a successful upload

Request:

POST /api/ingestions/{id}/retry

Expected response: 409 Conflict

{
  "detail": "Ingestion cannot be retried"
}

Only failed uploads can be retried. Pending, running and succeeded uploads cannot be retried.

#### Error handling

| HTTP code | Error | API response |
|---|---|---|
| 404 | Resource not found | Dataset not found / Ingestion not found |
| 409 | Business conflict | Dataset name already exists / Ingestion cannot be retried |
| 413 | File too large | File too large |
| 415 | Wrong content type | Expected text/csv |
| 422 | Invalid input | Validation error details |
| 503 | Database unavailable | Database unavailable |
| 500 | Unexpected programming error | Generic error message |

The frontend must handle both string and list formats in the JSON detail field.

It must never expose database passwords, connection strings or technical traces to the user.


## 6. Code layout and transactions

| Module | Responsibility | Dependencies | Important invariant/comment | Associated test |
|---|---|---|---|---|
| To fill in | One precise responsibility | Modules used | Protected rule | Scenario |

State who owns the **commit**, the **rollback**, how sessions are closed,
the **row lock** and serialisation. Describe the explicit initialisation and
the limit of create_all when the schema changes.

## 7. Argued decisions

| Decision | Option kept | Alternative studied | Concrete reason | Consequence/limit | Evidence or reference |
|---|---|---|---|---|---|
| To fill in | Choice | Alternative | Constraint satisfied | Cost or risk accepted | Reference |

A preference alone does not justify a choice. Link the decision to time,
the contract, reproducibility or the observed behaviour.

## 8. Risks and measures

| Risk | User effect | Detection | Planned measure | Remaining limit |
|---|---|---|---|---|
| API failure | To complete | To complete | To complete | To complete |
| Database failure | To complete | To complete | To complete | To complete |
| Loss of the node | To complete | To complete | To complete | To complete |
| Exposed **secret** | To complete | To complete | To complete | To complete |
| Forgotten cloud resource | To complete | To complete | To complete | To complete |

## 9. Cross review

Write down who reviewed the file, which ambiguities were found and fixed.
Identify the differences between the initial design and the final implementation.
Keep the unresolved questions and their effects, without presenting them as validated.

## Example of justification to adapt

**Example of form, to link to your work:** "We use one session
per request to separate users' transactions. The dependency closes
the session even if an error is raised. We check that ingestion is
idempotent by uploading the same file again and then reading the number of measurements."

Add the name of your module, the matching test and the observed limit.
Do not reuse this explanation if your implementation uses another
organisation: describe how it really works instead.
