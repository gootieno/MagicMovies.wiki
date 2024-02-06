# General API Information

* Content-Type: application/json
* Authorization: Bearer Token (for endpoints that require authentication)

## Authentication
### POST /auth/register
Registers a new user.

**body**
```json
{
  "email": "user@example.com",
  "username": "user123",
  "password": "password"
}
```
**Response: 201 Created**
```json
{
  "message": "User registered successfully.",
  "userId": "1"
}
```

### POST /auth/login
Authenticates a user and returns a token.

**body**
```json
{
  "email": "user@example.com",
  "password": "password"
}

```
**Response: 200 OK**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

## Movies
### GET /movies/upcoming
Lists upcoming Disney movies.

**Response: 200 OK**
```json
[
  {
    "id": 1,
    "title": "Movie Title",
    "description": "Description here.",
    "genre": "Animation",
    "release_date": "2023-12-25T00:00:00.000Z",
    "status": "upcoming"
  },
  ...
]

```

## Trivia
### GET /trivia/questions
Fetches trivia questions.

**Query Parameters:**
* movieId (optional): Filters questions by movie ID.

**Response: 200 OK**
```json
[
  {
    "id": 1,
    "question_text": "What year was 'Movie Title' released?",
    "options": ["2001", "2002", "2003", "2004"],
    "correct_option_index": 2,
    "difficulty": "medium"
  },
  ...
]
```

### POST /trivia/answer
Submits an answer to a trivia question. 

**body**
```json
{
  "questionId": 1,
  "selectedOptionIndex": 2
}
```

**Response: 200 OK**
```json
{
  "correct": true,
  "correctOptionIndex": 2
}
``` 

## Leaderboards
### GET /leaderboards
Fetches the leaderboard for trivia scores.

**Response: 200 OK**
```json
[
  {
    "username": "user123",
    "score": 1500
  },
  ...
]
```

## User Profile
### GET /users/me
Fetches the profile of the currently logged-in user.

**Headers:**
* Authorization: `Bearer <token>`

**Response: 200 OK**
```json
{
  "id": 1,
  "username": "user123",
  "email": "user@example.com",
  "roles": ["user"]
}
```