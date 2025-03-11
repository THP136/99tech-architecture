
# Scoreboard API Module

## Overview

The Scoreboard API Module is a backend service responsible for managing user scores and providing real-time updates to a website's scoreboard displaying the top 10 users. The module handles score updates triggered by user actions and ensures that the scoreboard reflects the latest top 10 scores through live updates. It includes security measures to prevent unauthorized score increases.

Key features:
- Updates user scores via authenticated API calls.
- Provides the current top 10 scores for initial scoreboard loading.
- Delivers live updates to the scoreboard using Server-Sent Events (SSE).
- Prevents abuse through authentication and rate limiting.

## API Endpoints

### 1. Update Score

- **Method:** POST
- **Path:** `/api/scores/update`
- **Authentication:** Required (e.g., JWT token in the `Authorization` header)
- **Body:** None
- **Description:** Increments the authenticated user's score by 1 upon completion of an action.
- **Response:**
  - `200 OK`: Score updated successfully.
  - `401 Unauthorized`: Authentication failed.
  - `429 Too Many Requests`: Rate limit exceeded.

- **Notes:** 
  - The `user_id` is extracted from the authentication token to ensure users can only update their own scores.
  - Each successful request increments the user's score by a fixed value of 1.

### 2. Get Top 10 Scores

- **Method:** GET
- **Path:** `/api/scores/top10`
- **Authentication:** Not required
- **Description:** Retrieves the current top 10 users with the highest scores, ordered by score descending and `user_id` ascending in case of ties.
- **Response:**
  - `200 OK`: JSON object containing the top 10 users.
  ```json
  {
    "top10": [
      {
        "user_id": "string",
        "username": "string",
        "score": "number"
      },
      ...
    ]
  }
  ```
- **Notes:**
  - This endpoint is used for the initial loading of the scoreboard.
  - Assumes usernames are unique for display purposes.

### 3. Live Updates (SSE)

- **Method:** GET
- **Path:** `/api/scores/live`
- **Authentication:** Not required
- **Description:** Establishes a Server-Sent Events (SSE) connection to receive real-time updates of the top 10 scores.
- **Events:**
  - When the top 10 scores change, the server sends an event with the new top 10 data in the same format as the `/api/scores/top10` response.
  
  ```json
  {
    "top10": [
      {
        "user_id": "string",
        "username": "string",
        "score": "number"
      },
      ...
    ]
  }
  ```

- **Notes:**
  - Clients connect to this endpoint to receive live updates whenever the top 10 changes.

## Authentication

- **Required for:** `/api/scores/update`
- **Mechanism:** Use a JWT (JSON Web Token) passed in the Authorization header.
- **Details:**
  - The token must contain the `user_id` to identify the authenticated user.
  - Only the authenticated user can increment their own score, preventing unauthorized updates to other users' scores.

## Rate Limiting

- **Purpose:** Prevent malicious users from inflating scores by sending excessive requests.
- **Implementation:** 
  - Apply rate limiting to the `/api/scores/update` endpoint.
  - **Suggested Limit:** 10 requests per user per minute.
  - **Response on Limit Exceeded:** `429 Too Many Requests`

## Live Updates Mechanism

- **Technology:** Server-Sent Events (SSE)
- **Process:**
  - The server maintains a list of connected SSE clients.
  - After each successful score update via `/api/scores/update`:
    - Update the user's score in the database.
    - Query the new top 10 scores (ordered by score descending, then user_id ascending).
    - Compare with the previous top 10.
    - If different, send the new top 10 data to all connected SSE clients.

- **Notes:**
  - This ensures the scoreboard reflects the latest top 10 in real-time.

## Database Schema

- **Table:** users
  - **Fields:**
    - `user_id`: string (primary key)
    - `username`: string (unique, for display on the scoreboard)
    - `score`: number (default: 0)

- **Operations:**
  - On `/api/scores/update`: Increment the score field by 1 for the specified `user_id`.
  - On `/api/scores/top10` and SSE updates: Query the top 10 users with `SELECT user_id, username, score FROM users ORDER BY score DESC, user_id ASC LIMIT 10`.

- **Notes:**
  - Ensure the `score` field is indexed for efficient top 10 queries.
  - Use atomic updates (e.g., transactions) to handle concurrent score increments.

## Additional Notes

- **Concurrency:** Ensure database operations are thread-safe to handle multiple simultaneous score updates.
- **Error Handling:** Implement logging for failed requests (e.g., authentication failures, database errors) to monitor and debug issues.

- **Assumptions:**
  - A user management system already exists, providing unique `user_id` and `username` values.
  - Each action completion increments the score by a fixed value of 1.

## Diagram

The flow of execution is illustrated in a sequence diagram below. (Note: Since this is a text document, the diagram is described; a graphical tool like Mermaid or PlantUML can be used to render it during implementation.)

### Sequence Diagram Description

**Participants:**
- Client (Website)
- Server (API Service)
- Database

**Flow:**
1. Client → Server: `GET /api/scores/top10`
   - Server queries the database for the top 10 scores.
   - Database returns the top 10 list.
   - Server responds with `200 OK` and the top 10 data.
2. Client → Server: `GET /api/scores/live`
   - Client establishes an SSE connection.
3. Client (after user action) → Server: `POST /api/scores/update` (with JWT token)
   - Server verifies the token and extracts `user_id`.
   - Server updates the user's score in the database (increment by 1).
   - Database confirms the update.
   - Server queries the new top 10 scores from the database.
   - If the top 10 changes, Server sends an SSE event with the new top 10 to all connected clients.
4. Server → Client: SSE event with updated top 10 data
   - Client updates the scoreboard display.

This sequence repeats as users complete actions, ensuring the scoreboard stays current.

## Comments for Improvement

- **Scalability:**
  - For high traffic, consider using a message queue (e.g., RabbitMQ, Redis Pub/Sub) to decouple score updates from top 10 calculations and broadcasts. A separate service could handle top 10 updates and SSE notifications.
  
- **Performance:**
  - Cache the top 10 scores in memory (e.g., Redis) to reduce database queries, updating the cache after each score change.
  - Use a more efficient data structure (e.g., a sorted set) to maintain the top 10 if frequent updates are expected.

- **Security:**
  - If feasible, validate action completion server-side (e.g., via a token issued when the action starts) to further prevent abuse, even though action details are out of scope.
  - Add logging and monitoring of score update patterns to detect and block suspicious activity.

- **Flexibility:**
  - Consider using WebSockets instead of SSE if two-way communication (e.g., client acknowledgments) becomes necessary in the future.
  - Allow configurable score increments per action if requirements change, modifying the `/api/scores/update` endpoint to accept a `score_increment` parameter.
