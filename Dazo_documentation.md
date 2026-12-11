# IM_SIA_DAZO — MovieHub REST API

**Project:** Movie Management System | **Course:** SIA101 / IM101 integration

## Table of Contents

- [1. Project overview](#1-project-overview)
- [2. Technologies](#2-technologies)
- [3. Project structure](#3-project-structure)
- [4. Database design](#4-database-design)
- [5. Installation and configuration](#5-installation-and-configuration)
- [6. API endpoints](#6-api-endpoints)
- [7. Authentication in Postman](#7-authentication-in-postman)
- [8. CRUD demonstration in Postman](#8-crud-demonstration-in-postman)
- [9. Authorization and data integrity](#9-authorization-and-data-integrity)
- [10. HTTP status codes and troubleshooting](#10-http-status-codes-and-troubleshooting)
- [11. Testing checklist](#11-testing-checklist)
- [12. Security and verification notes](#12-security-and-verification-notes)
- [13. Conclusion](#13-conclusion)
- [14. GitHub submission](#14-github-submission)

## 1. Project overview

MovieHub REST API is a modular Node.js and Express backend that manages movie information in Firebase Cloud Firestore. It uses the same `fir-dazo` Firebase project as the existing MovieHub React application. Both applications share the database; the React application is not necessarily consuming this REST API.

### Objectives

- Implement Create, Read, Update and Delete (CRUD) operations for six collections.
- Authenticate users using Firebase Authentication.
- Validate data and document-ID relationships before writing records.
- Restrict modifications to authorized record owners.
- Demonstrate API operations using Postman.

## 2. Technologies

| Technology | Purpose |
|---|---|
| Node.js (22.13+ recommended) | JavaScript runtime |
| Express ^5.3.0 | HTTP routing and middleware |
| Firebase Admin SDK ^14.5.1 | Firestore access and ID token verification |
| Firebase Authentication | Email/password registration and login |
| dotenv ^18.0.10 | Environment configuration |
| cors ^2.8.6 | Browser cross-origin access configuration |
| Postman | API testing |
| Visual Studio Code | Development environment |

## 3. Project structure

```text
IM_SIA_DAZO/
├── configuration/
│   └── firebaseConfig.js
├── controllers/
│   ├── actorController.js
│   ├── baseController.js
│   ├── directorController.js
│   ├── genreController.js
│   ├── movieActorController.js
│   ├── movieController.js
│   ├── reviewController.js
│   └── schema.js
├── credentials/
│   └── serviceAccountKey.json (local private credential)
├── middleware/
│   └── auth.js
├── routes/
│   ├── actorRoutes.js
│   ├── authRoutes.js
│   ├── directorRoutes.js
│   ├── genreRoutes.js
│   ├── movieActorRoutes.js
│   ├── movieRoutes.js
│   └── reviewRoutes.js
├── original-source/ (backup)
├── node_modules/
├── .env
├── .gitignore
├── API_TESTING.md
├── README-PRESERVED.md
├── package.json
├── package-lock.json
├── server.js
└── testFirestore.js
```

`server.js` loads the environment, configures Express and mounts the routes. Route modules map HTTP methods to controllers. The movie controller exposes explicit CRUD functions; other collection controllers use the shared base controller and collection-specific validation. `schema.js` defines fields, validation and relationships. `auth.js` verifies Firebase ID tokens. `firebaseConfig.js` initializes Firebase and checks the service account project ID.

## 4. Database design

All new records receive a numeric collection-specific ID, a prefixed Firestore document ID, and `ownerId` (Firebase user UID). The API response includes the document ID as `id`.

| Collection | Document ID example | Numeric ID field | Other fields |
|---|---|---|---|
| movies | mv001 | movieId | title, description, releaseYear, genreId, directorId, duration, rating, receivedOscar, posterURL, backdropURL, trailerURL |
| genres | g001 | genreId | genreName, description |
| directors | d001 | directorId | firstName, lastName, nationality, birthyear |
| actors | a001 | actorId | firstName, lastName, nationality, birthyear |
| movieActors | ma001 | movieActorId | movieId, actorId, characterName |
| reviews | r001 | reviewId | movieId, reviewerName, rating, comment, reviewDate |

### Relationships

```mermaid
erDiagram
    GENRES ||--o{ MOVIES : categorizes
    DIRECTORS ||--o{ MOVIES : directs
    MOVIES ||--o{ MOVIE_ACTORS : features
    ACTORS ||--o{ MOVIE_ACTORS : portrays
    MOVIES ||--o{ REVIEWS : receives
```

References use Firestore document IDs (strings), not numeric ID fields. `movieActors` implements the many-to-many relationship between movies and actors. The movie controller also maintains legacy frontend aliases `About`, `releaseDate`, `poster`, `GotOscar` and `Director`.

### Validation

Text fields must be nonempty and at most 10,000 characters. Years must be integers between 1800 and the current year plus five. Duration must be a positive integer; ratings must be numeric from 0 to 10; `receivedOscar` must be Boolean. Review dates must be valid `YYYY-MM-DD` strings. Movie URLs are optional and must use HTTP or HTTPS when provided. Referenced documents must exist. IDs and ownership are assigned by the server rather than supplied by the client.

## 5. Installation and configuration

1. Extract the ZIP and open the innermost `IM_SIA_DAZO` folder containing `server.js` and `package.json` in VS Code.
2. Install dependencies:

```powershell
npm install
```

3. In Firebase Console, select `fir-dazo`, enable Email/Password under Authentication, and obtain the Web API key from Project settings. Generate or securely obtain an Admin SDK service account key for the same project and save it locally as `credentials/serviceAccountKey.json`.
4. Create `.env` beside `server.js`:

```env
FIREBASE_PROJECT_ID=fir-dazo
FIREBASE_WEB_API_KEY=YOUR_ACTUAL_FIREBASE_WEB_API_KEY
PORT=3000
CLIENT_ORIGIN=http://localhost:5173
```

5. Test Firestore and start the API:

```powershell
node --env-file=.env testFirestore.js
npm start
```

Alternatively, run `node server.js`; the current server loads dotenv automatically. Keep the terminal running. The startup message should show `Firebase Web API Key: FOUND`.

Base URL: `http://localhost:3000`. Test `GET /health`; a successful response is `{"status":"ok","database":"connected"}`.

## 6. API endpoints

| Method | Endpoint | Authentication |
|---|---|---|
| GET | / | None |
| GET | /health | None |
| POST | /api/auth/register | None |
| POST | /api/auth/login | None |

The following CRUD pattern applies to each resource path listed below.

| Method | Path | Operation | Authentication | Success |
|---|---|---|---|---|
| GET | /api/{resource} | Read all | None | 200 |
| GET | /api/{resource}/{id} | Read one | None | 200 |
| POST | /api/{resource} | Create | Bearer token | 201 |
| PUT | /api/{resource}/{id} | Update | Bearer token, owner | 200 |
| PATCH | /api/{resource}/{id} | Partial update | Bearer token, owner | 200 |
| DELETE | /api/{resource}/{id} | Delete | Bearer token, owner | 200 |

| Resource | Collection |
|---|---|
| /api/movies | movies |
| /api/genres | genres |
| /api/directors | directors |
| /api/actors | actors |
| /api/movie-actors | movieActors |
| /api/reviews | reviews |

Both PUT and PATCH merge supplied fields with the existing record in this implementation.


### Complete endpoint reference

All IDs and responses below are illustrative. Use actual document IDs and the same authenticated owner. GET and DELETE have no request body. PUT and PATCH both merge fields in this API. For write requests use `Authorization: Bearer <idToken>` and for JSON bodies use `Content-Type: application/json`.

#### movies

| Method | Endpoint | Authentication | Success |
|---|---|---|---|
| GET | `/api/movies` | None | 200 |
| GET | `/api/movies/mv028` | None | 200 |
| POST | `/api/movies` | Bearer token | 201 |
| PUT | `/api/movies/mv028` | Bearer token, authorized owner | 200 |
| PATCH | `/api/movies/mv028` | Bearer token, authorized owner | 200 |
| DELETE | `/api/movies/mv028` | Bearer token, authorized owner | 200 |
**POST / PUT sample request body**

```json
{
  "title": "MovieHub Demo Movie",
  "description": "Temporary movie",
  "releaseYear": 2024,
  "genreId": "g001",
  "directorId": "d001",
  "duration": 100,
  "rating": 8,
  "receivedOscar": false,
  "posterURL": "",
  "backdropURL": "",
  "trailerURL": ""
}
```

**PATCH sample request body**

```json
{
  "rating": 9
}
```

**GET by ID sample response (200)**

```json
{
  "title": "MovieHub Demo Movie",
  "description": "Temporary movie",
  "releaseYear": 2024,
  "genreId": "g001",
  "directorId": "d001",
  "duration": 100,
  "rating": 8,
  "receivedOscar": false,
  "posterURL": "",
  "backdropURL": "",
  "trailerURL": "",
  "movieId": 28,
  "ownerId": "USER_UID",
  "id": "mv028"
}
```

**GET all sample response (200)**

```json
[
  {
    "title": "MovieHub Demo Movie",
    "description": "Temporary movie",
    "releaseYear": 2024,
    "genreId": "g001",
    "directorId": "d001",
    "duration": 100,
    "rating": 8,
    "receivedOscar": false,
    "posterURL": "",
    "backdropURL": "",
    "trailerURL": "",
    "movieId": 28,
    "ownerId": "USER_UID",
    "id": "mv028"
  }
]
```

**POST sample response (201)**

```json
{
  "message": "Record created",
  "record": {
    "title": "MovieHub Demo Movie",
    "description": "Temporary movie",
    "releaseYear": 2024,
    "genreId": "g001",
    "directorId": "d001",
    "duration": 100,
    "rating": 8,
    "receivedOscar": false,
    "posterURL": "",
    "backdropURL": "",
    "trailerURL": "",
    "movieId": 28,
    "ownerId": "USER_UID",
    "id": "mv028"
  }
}
```

**PUT / PATCH sample response (200; PATCH example)**

```json
{
  "message": "Record updated",
  "record": {
    "title": "MovieHub Demo Movie",
    "description": "Temporary movie",
    "releaseYear": 2024,
    "genreId": "g001",
    "directorId": "d001",
    "duration": 100,
    "rating": 9,
    "receivedOscar": false,
    "posterURL": "",
    "backdropURL": "",
    "trailerURL": "",
    "movieId": 28,
    "ownerId": "USER_UID",
    "id": "mv028"
  }
}
```

**DELETE sample response (200)**

```json
{
  "message": "Record deleted",
  "id": "mv028"
}
```

#### actors

| Method | Endpoint | Authentication | Success |
|---|---|---|---|
| GET | `/api/actors` | None | 200 |
| GET | `/api/actors/a075` | None | 200 |
| POST | `/api/actors` | Bearer token | 201 |
| PUT | `/api/actors/a075` | Bearer token, authorized owner | 200 |
| PATCH | `/api/actors/a075` | Bearer token, authorized owner | 200 |
| DELETE | `/api/actors/a075` | Bearer token, authorized owner | 200 |
**POST / PUT sample request body**

```json
{
  "firstName": "Sample",
  "lastName": "Actor",
  "nationality": "Filipino",
  "birthyear": 1980
}
```

**PATCH sample request body**

```json
{
  "firstName": "Updated"
}
```

**GET by ID sample response (200)**

```json
{
  "firstName": "Sample",
  "lastName": "Actor",
  "nationality": "Filipino",
  "birthyear": 1980,
  "actorId": 75,
  "ownerId": "USER_UID",
  "id": "a075"
}
```

**GET all sample response (200)**

```json
[
  {
    "firstName": "Sample",
    "lastName": "Actor",
    "nationality": "Filipino",
    "birthyear": 1980,
    "actorId": 75,
    "ownerId": "USER_UID",
    "id": "a075"
  }
]
```

**POST sample response (201)**

```json
{
  "message": "Record created",
  "record": {
    "firstName": "Sample",
    "lastName": "Actor",
    "nationality": "Filipino",
    "birthyear": 1980,
    "actorId": 75,
    "ownerId": "USER_UID",
    "id": "a075"
  }
}
```

**PUT / PATCH sample response (200; PATCH example)**

```json
{
  "message": "Record updated",
  "record": {
    "firstName": "Updated",
    "lastName": "Actor",
    "nationality": "Filipino",
    "birthyear": 1980,
    "actorId": 75,
    "ownerId": "USER_UID",
    "id": "a075"
  }
}
```

**DELETE sample response (200)**

```json
{
  "message": "Record deleted",
  "id": "a075"
}
```

#### directors

| Method | Endpoint | Authentication | Success |
|---|---|---|---|
| GET | `/api/directors` | None | 200 |
| GET | `/api/directors/d028` | None | 200 |
| POST | `/api/directors` | Bearer token | 201 |
| PUT | `/api/directors/d028` | Bearer token, authorized owner | 200 |
| PATCH | `/api/directors/d028` | Bearer token, authorized owner | 200 |
| DELETE | `/api/directors/d028` | Bearer token, authorized owner | 200 |
**POST / PUT sample request body**

```json
{
  "firstName": "Sample",
  "lastName": "Director",
  "nationality": "Filipino",
  "birthyear": 1979
}
```

**PATCH sample request body**

```json
{
  "nationality": "Canadian"
}
```

**GET by ID sample response (200)**

```json
{
  "firstName": "Sample",
  "lastName": "Director",
  "nationality": "Filipino",
  "birthyear": 1979,
  "directorId": 28,
  "ownerId": "USER_UID",
  "id": "d028"
}
```

**GET all sample response (200)**

```json
[
  {
    "firstName": "Sample",
    "lastName": "Director",
    "nationality": "Filipino",
    "birthyear": 1979,
    "directorId": 28,
    "ownerId": "USER_UID",
    "id": "d028"
  }
]
```

**POST sample response (201)**

```json
{
  "message": "Record created",
  "record": {
    "firstName": "Sample",
    "lastName": "Director",
    "nationality": "Filipino",
    "birthyear": 1979,
    "directorId": 28,
    "ownerId": "USER_UID",
    "id": "d028"
  }
}
```

**PUT / PATCH sample response (200; PATCH example)**

```json
{
  "message": "Record updated",
  "record": {
    "firstName": "Sample",
    "lastName": "Director",
    "nationality": "Canadian",
    "birthyear": 1979,
    "directorId": 28,
    "ownerId": "USER_UID",
    "id": "d028"
  }
}
```

**DELETE sample response (200)**

```json
{
  "message": "Record deleted",
  "id": "d028"
}
```

#### genres

| Method | Endpoint | Authentication | Success |
|---|---|---|---|
| GET | `/api/genres` | None | 200 |
| GET | `/api/genres/g015` | None | 200 |
| POST | `/api/genres` | Bearer token | 201 |
| PUT | `/api/genres/g015` | Bearer token, authorized owner | 200 |
| PATCH | `/api/genres/g015` | Bearer token, authorized owner | 200 |
| DELETE | `/api/genres/g015` | Bearer token, authorized owner | 200 |
**POST / PUT sample request body**

```json
{
  "genreName": "Demo Adventure",
  "description": "Temporary genre"
}
```

**PATCH sample request body**

```json
{
  "description": "Updated description"
}
```

**GET by ID sample response (200)**

```json
{
  "genreName": "Demo Adventure",
  "description": "Temporary genre",
  "genreId": 15,
  "ownerId": "USER_UID",
  "id": "g015"
}
```

**GET all sample response (200)**

```json
[
  {
    "genreName": "Demo Adventure",
    "description": "Temporary genre",
    "genreId": 15,
    "ownerId": "USER_UID",
    "id": "g015"
  }
]
```

**POST sample response (201)**

```json
{
  "message": "Record created",
  "record": {
    "genreName": "Demo Adventure",
    "description": "Temporary genre",
    "genreId": 15,
    "ownerId": "USER_UID",
    "id": "g015"
  }
}
```

**PUT / PATCH sample response (200; PATCH example)**

```json
{
  "message": "Record updated",
  "record": {
    "genreName": "Demo Adventure",
    "description": "Updated description",
    "genreId": 15,
    "ownerId": "USER_UID",
    "id": "g015"
  }
}
```

**DELETE sample response (200)**

```json
{
  "message": "Record deleted",
  "id": "g015"
}
```

#### movie-actors

| Method | Endpoint | Authentication | Success |
|---|---|---|---|
| GET | `/api/movie-actors` | None | 200 |
| GET | `/api/movie-actors/ma082` | None | 200 |
| POST | `/api/movie-actors` | Bearer token, authorized owner | 201 |
| PUT | `/api/movie-actors/ma082` | Bearer token, authorized owner | 200 |
| PATCH | `/api/movie-actors/ma082` | Bearer token, authorized owner | 200 |
| DELETE | `/api/movie-actors/ma082` | Bearer token, authorized owner | 200 |
**POST / PUT sample request body**

```json
{
  "movieId": "mv028",
  "actorId": "a075",
  "characterName": "Main Character"
}
```

**PATCH sample request body**

```json
{
  "characterName": "Lead Character"
}
```

**GET by ID sample response (200)**

```json
{
  "movieId": "mv028",
  "actorId": "a075",
  "characterName": "Main Character",
  "movieActorId": 82,
  "ownerId": "USER_UID",
  "id": "ma082"
}
```

**GET all sample response (200)**

```json
[
  {
    "movieId": "mv028",
    "actorId": "a075",
    "characterName": "Main Character",
    "movieActorId": 82,
    "ownerId": "USER_UID",
    "id": "ma082"
  }
]
```

**POST sample response (201)**

```json
{
  "message": "Record created",
  "record": {
    "movieId": "mv028",
    "actorId": "a075",
    "characterName": "Main Character",
    "movieActorId": 82,
    "ownerId": "USER_UID",
    "id": "ma082"
  }
}
```

**PUT / PATCH sample response (200; PATCH example)**

```json
{
  "message": "Record updated",
  "record": {
    "movieId": "mv028",
    "actorId": "a075",
    "characterName": "Lead Character",
    "movieActorId": 82,
    "ownerId": "USER_UID",
    "id": "ma082"
  }
}
```

**DELETE sample response (200)**

```json
{
  "message": "Record deleted",
  "id": "ma082"
}
```

#### reviews

| Method | Endpoint | Authentication | Success |
|---|---|---|---|
| GET | `/api/reviews` | None | 200 |
| GET | `/api/reviews/r002` | None | 200 |
| POST | `/api/reviews` | Bearer token | 201 |
| PUT | `/api/reviews/r002` | Bearer token, authorized owner | 200 |
| PATCH | `/api/reviews/r002` | Bearer token, authorized owner | 200 |
| DELETE | `/api/reviews/r002` | Bearer token, authorized owner | 200 |
**POST / PUT sample request body**

```json
{
  "movieId": "mv028",
  "reviewerName": "Test Reviewer",
  "rating": 8,
  "comment": "Enjoyable movie.",
  "reviewDate": "2026-12-11"
}
```

**PATCH sample request body**

```json
{
  "rating": 9
}
```

**GET by ID sample response (200)**

```json
{
  "movieId": "mv028",
  "reviewerName": "Test Reviewer",
  "rating": 8,
  "comment": "Enjoyable movie.",
  "reviewDate": "2026-12-11",
  "reviewId": 2,
  "ownerId": "USER_UID",
  "id": "r002"
}
```

**GET all sample response (200)**

```json
[
  {
    "movieId": "mv028",
    "reviewerName": "Test Reviewer",
    "rating": 8,
    "comment": "Enjoyable movie.",
    "reviewDate": "2026-12-11",
    "reviewId": 2,
    "ownerId": "USER_UID",
    "id": "r002"
  }
]
```

**POST sample response (201)**

```json
{
  "message": "Record created",
  "record": {
    "movieId": "mv028",
    "reviewerName": "Test Reviewer",
    "rating": 8,
    "comment": "Enjoyable movie.",
    "reviewDate": "2026-12-11",
    "reviewId": 2,
    "ownerId": "USER_UID",
    "id": "r002"
  }
}
```

**PUT / PATCH sample response (200; PATCH example)**

```json
{
  "message": "Record updated",
  "record": {
    "movieId": "mv028",
    "reviewerName": "Test Reviewer",
    "rating": 9,
    "comment": "Enjoyable movie.",
    "reviewDate": "2026-12-11",
    "reviewId": 2,
    "ownerId": "USER_UID",
    "id": "r002"
  }
}
```

**DELETE sample response (200)**

```json
{
  "message": "Record deleted",
  "id": "r002"
}
```

#### Server and authentication endpoints

`GET /` (200):

```json
{
  "message": "SIA101 REST API Server is running!",
  "status": "Online",
  "project": "MovieHub"
}
```

`GET /health` (200):

```json
{
  "status": "ok",
  "database": "connected"
}
```

`POST /api/auth/register` and `POST /api/auth/login` request:

```json
{
  "email": "test@example.com",
  "password": "YOUR_TEST_PASSWORD"
}
```

Registration response (200):

```json
{
  "message": "Registration successful",
  "uid": "USER_UID",
  "email": "test@example.com",
  "idToken": "FIREBASE_ID_TOKEN",
  "refreshToken": "REFRESH_TOKEN",
  "expiresIn": "3600"
}
```

Login returns the same fields with message `Login successful`. Neither endpoint requires a Bearer token.

## 7. Authentication in Postman

Create a Postman environment with `BASE_URL` set to `http://localhost:3000`. For registration or login, choose POST, Authorization → No Auth, Body → raw → JSON. Use `{{BASE_URL}}/api/auth/register` or `{{BASE_URL}}/api/auth/login`.

```json
{
  "email": "test@example.com",
  "password": "YOUR_TEST_PASSWORD"
}
```

Expected successful login response (illustrative):

```json
{
  "message": "Login successful",
  "uid": "USER_UID",
  "email": "test@example.com",
  "idToken": "FIREBASE_ID_TOKEN",
  "refreshToken": "REFRESH_TOKEN",
  "expiresIn": "3600"
}
```

Copy the `idToken` into Authorization → Bearer Token for write requests. Do not use the refresh token. Login and registration use Firebase Identity Toolkit REST endpoints; the middleware verifies ID tokens, including revocation. Log in again when the token expires.

## 8. CRUD demonstration in Postman

For each POST/PUT/PATCH request, choose Body → raw → **JSON**, not Text. Ensure `Content-Type: application/json`. Use a test account and temporary records; these operations write to the same database as the original MovieHub website.

### Create a genre — POST /api/genres

```json
{"genreName":"Demo Adventure","description":"Temporary demonstration genre"}
```

### Create a director — POST /api/directors

```json
{"firstName":"Sample","lastName":"Director","birthyear":1979,"nationality":"Filipino"}
```

### Create an actor — POST /api/actors

```json
{"firstName":"Sample","lastName":"Actor","birthyear":1980,"nationality":"Filipino"}
```

### Create a movie — POST /api/movies

Replace the example genre and director IDs with the actual `record.id` values returned above.

```json
{
  "title":"MovieHub Demo Movie",
  "description":"A temporary movie for API testing.",
  "releaseYear":2024,
  "genreId":"g001",
  "directorId":"d001",
  "duration":100,
  "rating":8,
  "receivedOscar":false,
  "posterURL":"",
  "backdropURL":"",
  "trailerURL":""
}
```

### Assign cast — POST /api/movie-actors

Use the actual newly created movie and actor IDs.

```json
{"movieId":"mv028","actorId":"a001","characterName":"Main Character"}
```

### Create a review — POST /api/reviews

```json
{"movieId":"mv028","reviewerName":"Test Reviewer","rating":9,"comment":"Enjoyable movie.","reviewDate":"2026-12-11"}
```

Replace `mv028` with the actual movie ID. Each successful creation returns HTTP 201 and an object with `message: "Record created"` and `record` containing the saved fields and ID.

### Read records

Send `GET /api/movies` to list movies, or `GET /api/movies/mv028` to retrieve one. Substitute the actual document ID. The same pattern works for all six collections.

### Update a record

Send `PATCH /api/movies/mv028` with the owner's Bearer token:

```json
{"rating":9}
```

Expected: HTTP 200, `message: "Record updated"`, and the updated record. To update a director, for example, send `PUT /api/directors/{actual-id}` with `{"nationality":"Canadian"}` using the owner's token.

### Delete records

Send DELETE with the owner's Bearer token. Delete the temporary review and cast relationship first, then the movie, then its temporary actor, director and genre. Use their actual returned IDs. No JSON body is needed. Expected response: `{"message":"Record deleted","id":"actual-id"}`.

## 9. Authorization and data integrity

- Reads are public. All six resource write routes require a valid Firebase ID token.
- Creation sets `ownerId` to the authenticated UID. Update and delete require the existing owner, except cast operations use the parent movie owner's UID.
- Existing records without ownership remain readable but generally cannot be updated/deleted through the API. Do not blindly assign ownership.
- Transactions generate sequential IDs by scanning the collection, validate references, and perform writes. Deleted highest IDs may be reused; this is a small-project approach rather than a permanent sequence counter.
- Deleting a referenced movie, actor, director or genre returns 409 until linked records are removed. Reviews are owned by their creators, so a movie owner may not be able to remove another user's review.
- Firebase Admin SDK bypasses Firestore Security Rules. API authorization is implemented in middleware/controllers; direct React access requires separately configured Firestore rules. The archive does not establish that deployed rules are correct.
- Public reads expose stored fields, including owner IDs where present. The API is intended for classroom demonstration; production use requires additional privacy, rate-limiting and scalability review.

## 10. HTTP status codes and troubleshooting

| Status / error | Meaning and action |
|---|---|
| 200 OK | Successful read, update, delete or authentication |
| 201 Created | New record created |
| 400 Bad Request | Missing/invalid fields, invalid JSON or nonexistent reference. Check Body → raw → JSON. |
| 401 Unauthorized | Missing/invalid/expired token or failed login. Obtain a new token. |
| 403 Forbidden | Authenticated user is not the authorized owner. |
| 404 Not Found | Incorrect endpoint/method or missing document. Login uses POST, not GET. |
| 409 Conflict | Linked records prevent deletion. |
| 429 Too Many Requests | Firebase authentication attempt limit. |
| 500 Internal Server Error | Inspect the server terminal. |
| 502 Bad Gateway | Authentication service could not be contacted. |
| 503 Service Unavailable | Missing Web API key for auth or unavailable database on /health. |
| ENOENT package.json | Open the innermost project folder before npm install. |
| MODULE_NOT_FOUND serviceAccountKey.json | Supply the correct local service account key. |
| firstName is required despite visible field | Change raw Text to JSON and check Content-Type. |
| Invalid or missing title | Movie endpoint requires movie data, not actor/director data. |
| HTTP Request not found in Postman UI | Reopen or recreate the saved request; this alone is not an API response. |

If login still reports a missing API key, stop the old server, verify the `.env` file and restart the correct project. Use the direct localhost URL to rule out Postman environment mistakes. Check key presence without displaying it:

```powershell
node --env-file=.env -e "console.log(process.env.FIREBASE_WEB_API_KEY ? 'FOUND' : 'MISSING')"
```

## 11. Testing checklist

- [ ] Firestore connection and health endpoint return success.
- [ ] Registration and login return valid tokens.
- [ ] GET all and GET by ID work for all six collections.
- [ ] POST, PUT/PATCH and DELETE work for temporary records in each collection.
- [ ] Invalid JSON and missing fields return 400.
- [ ] Nonexistent references return 400.
- [ ] Missing or expired token returns 401.
- [ ] A second account cannot modify another owner's movie (403).
- [ ] Deletion of a referenced record returns 409.
- [ ] Successful changes are visible in Firestore and the existing MovieHub application where applicable.
- [ ] Temporary test records are removed and screenshots contain no secrets.

## 12. Security and verification notes

Keep `.env`, service account JSON, passwords and tokens private. The project's `.gitignore` excludes `.env`, `credentials/` and `node_modules/`. Do not distribute the credential-bearing ZIP publicly; if a private key was exposed, revoke it and issue a replacement. Change exposed passwords. The documentation intentionally contains placeholders instead of actual credentials.

This document is based on static inspection of the supplied `IM_SIA_DAZO (2).zip`, including the current server, schema, controllers, authentication and route files. Example responses and IDs are illustrative, not recorded test results. Live CRUD, authentication and deployed Firestore rules have not been independently verified for this documentation.

## 13. Conclusion

MovieHub REST API provides a modular backend for managing movies, genres, directors, actors, cast relationships and reviews in the existing Firebase database. Its route, controller, schema and authentication layers support CRUD demonstrations, reference validation and ownership-based access control using Postman.

## 14. GitHub submission

### Part B — GitHub documentation and project submission (30 points)

| Requirement | Points | Evidence / action |
|---|---:|---|
| Complete Express REST API source code | 5 | Upload source folders, server.js, testFirestore.js, package.json and package-lock.json to GitHub. |
| README.md overview, technologies and structure | 5 | Sections 1–3. |
| Installation, dependencies, environment and setup | 5 | Section 5 and package.json. |
| All endpoints, methods, authentication and sample requests/responses | 10 | Sections 6–8 and 10. |
| Exclude sensitive credentials and submit repository link | 5 | Follow the steps below; submit the actual repository URL. |
| Total | 30 | |

### Prepare the repository

Save this document as `README.md` in the innermost project folder. Ensure `.gitignore` includes:

```gitignore
node_modules/
.env
.env.*
!.env.example
credentials/
serviceAccountKey.json
```

Inspect backup folders such as `original-source/` for credentials before uploading; exclude any sensitive backups. Never upload Postman exports containing passwords or tokens. If credentials were previously committed, ignoring them does not remove them from Git history; revoke exposed keys and remove sensitive history before publishing.

Create an empty GitHub repository named `IM_SIA_DAZO`. In the project terminal, run:

```powershell
git init
git add .
git status
```

Review staged files and remove any sensitive files from staging before proceeding. Then run:

```powershell
git commit -m "Submit MovieHub REST API"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/IM_SIA_DAZO.git
git push -u origin main
```

If a remote already exists, inspect it with `git remote -v` and use the correct repository rather than adding a duplicate. Open the repository, verify README rendering and clickable contents, confirm source files are present and credentials are absent.

**GitHub repository link:** Replace this placeholder with your actual repository URL before submission: `https://github.com/YOUR_USERNAME/IM_SIA_DAZO`

Repository creation, upload and live testing must be completed by the student; this README does not claim those actions have been performed.
