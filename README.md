# exercise-ranking-service
 
A Spring Boot REST API for recording users' exercises and computing a **ranking**
of users by the points they earned over the last 28 days. Built as a coding task,
it demonstrates a clean layered architecture (controller → service → repository),
input validation, centralized error handling, Basic-Auth security, and
auto-generated OpenAPI documentation.
 
## What it does
 
- Stores exercises for users (type, description, start time, duration, calories).
- Prevents **overlapping** exercises for the same user.
- Calculates a ranking for a set of users based on exercises in the **past 28 days**.
### Ranking rules
 
- Only exercises that started or finished within the last 28 days count. (The
  window is the start of the day 28 days ago up to the start of today.)
- An exercise's points = its `calories` if provided; otherwise
  `duration (seconds) × the exercise type's coefficient`.
- Users are sorted by **points descending**; ties are broken by the **most recent
  exercise** first.
- Users who didn't exercise in the window are still returned, with `0.0` points.
Exercise type coefficients (`ExerciseType`):
 
| Type | Coefficient |
|------|-------------|
| RUNNING | 1.04 |
| SWIMMING | 1.12 |
| STRENGTH_TRAINING | 1.23 |
| CIRCUIT_TRAINING | 1.34 |
 
## Tech stack
 
- Java 11, Spring Boot 2.5.2
- Spring Web (REST), Spring Data JPA, Bean Validation
- Spring Security (HTTP Basic, method-level `@Secured`)
- H2 in-memory database (`create-drop`)
- OpenAPI / Swagger UI (springdoc + springfox)
- Spring Boot Actuator (health, info, metrics)
- Gradle (wrapper included) with Checkstyle
## API
 
All endpoints produce/consume JSON and require the `ADMIN` role via HTTP Basic auth.
 
| Method | Path | Description | Success |
|--------|------|-------------|---------|
| `POST` | `/exercise` | Insert a new exercise (id is generated). | `201 Created` |
| `PUT`  | `/exercise/{exerciseId}` | Update an exercise. `id`, `userId`, and `type` cannot be changed. | `200 OK` |
| `GET`  | `/ranking?userIds=1,2,3` | Ranking for the given user ids. | `200 OK` |
| `GET`  | `/` | Redirects to the Swagger UI. | — |
 
### Error handling
 
A `@ControllerAdvice` maps exceptions to consistent JSON error responses:
 
- `400 Bad Request` — validation failures, `IllegalArgumentException`, `ConflictException` (overlapping exercise), `SecurityException` (user mismatch on update).
- `404 Not Found` — `NotFoundException` (exercise id doesn't exist).
## Security
 
Security is configured in `SecurityConfig` with a single in-memory user:
 
| Username | Password | Role |
|----------|----------|------|
| `admin` | `adminPassword` | `ADMIN` |
 
The controllers are annotated `@Secured("ROLE_ADMIN")`, so the business endpoints
require these credentials. (These are demo credentials for a coding task — do not
use them in production.)
 
## Running
 
Requires JDK 11+. From the project root:
 
```bash
./gradlew bootRun
```
 
The app starts on `http://localhost:8080`.
 
- **Swagger UI / API docs:** http://localhost:8080/api-docs/
- **H2 console:** http://localhost:8080/h2-console (enabled in config)
- **Actuator:** `/actuator/health`, `/actuator/info`, `/actuator/metrics`
## Example requests
 
Create an exercise:
 
```bash
curl -u admin:adminPassword -X POST http://localhost:8080/exercise \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 1,
    "type": "RUNNING",
    "description": "Morning run",
    "startTime": "2021-06-24T08:00:00.000000Z",
    "duration": 1800,
    "calories": 250.0
  }'
```
 
Get a ranking:
 
```bash
curl -u admin:adminPassword "http://localhost:8080/ranking?userIds=1,2,3"
```
 
### ExerciseDTO fields
 
| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `userId` | number | yes | |
| `type` | enum | yes | one of the `ExerciseType` values |
| `description` | string | yes | non-blank |
| `startTime` | date-time | yes | ISO-8601, e.g. `2021-06-24T08:00:00.000000Z` |
| `duration` | number | yes | seconds |
| `calories` | number | no | if omitted, points are derived from duration × type coefficient |
 
## Build & test
 
```bash
./gradlew build     # compile, run Checkstyle, run tests
./gradlew test      # tests only
```
 
Checkstyle rules live in `config/checkstyle/checkstyle.xml`.
 
## Project structure
 
```
src/main/java/com/exercise/ranking/
├── Application.java            # Spring Boot entry point
├── facade/                     # REST controllers + DTOs + error handling
│   ├── ExerciseApiController   # POST/PUT /exercise
│   ├── RankingApiController    # GET /ranking
│   ├── HomeController          # redirect to Swagger UI
│   └── dto/                    # ExerciseDTO, RankingUserDTO
├── service/                    # ExerciseService (business + ranking logic)
│   └── exception/              # Conflict / NotFound / Security exceptions
├── dao/                        # ExerciseRepository (Spring Data JPA)
├── model/                      # Exercise, ExerciseType, RankingUser
├── security/                   # SecurityConfig (HTTP Basic)
├── swaggerconfig/              # OpenAPI/Swagger setup
└── logging/                    # request-logging interceptor
```
 
## License
 
TODO: add a license (e.g. MIT) if you want others to reuse this.
 
