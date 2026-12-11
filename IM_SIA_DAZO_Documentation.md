# IM_SIA_DAZO — MovieHub REST API

**Project:** Movie Management System | **Course:** SIA101 / IM101 integration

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
