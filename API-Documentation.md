## Overview
The Event Reservation System API allows users to manage events, register for events, and provide feedback. It serves as the backend for the Event Reservation System web application, facilitating communication between the frontend and backend.

## Authentication
The API uses JWT (JSON Web Tokens) for authentication. Include the token in the Authorization header for all requests that require authentication:
```bash
Authorization: Bearer <your_token_here>
```
## Base URL
```bash
http://localhost:8000/api/
```

## Endpoints
### Token Management

#### Obtain Token
- **Path:** `/api/token/pair`
- **Method:** `POST`
- **Description:** Obtain a token pair (access and refresh).
- **Request Parameters:**
  - `username` (string, required)
  - `password` (string, required)
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
      "username": "string",
      "refresh": "string",
      "access": "string"
    }
    ```

#### Refresh Token
- **Path:** `/api/token/refresh`
- **Method:** `POST`
- **Description:** Refresh an expired access token using a refresh token.
- **Request Parameters:**
  - `refresh` (string, required)
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
      "username": "string",
      "refresh": "string",
    }
    ```

#### Verify Token
- **Path:** `/api/token/verify`
- **Method:** `POST`
- **Description:** Verify the validity of an access token.
- **Request Parameters:**
  - `token` (string, required)
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {}
    ```

---

### User Management

#### Create User
- **Path:** `/api/users/register`
- **Method:** `POST`
- **Description:** Registers a new user.
- **Request Parameters:**
  - `username` (string, required)
  - `password` (string, required)
  - `password2` (string, required) 
  - `first_name` (string, required)  
  - `last_name` (string, required) 
  - `birth_date` (string($date), required)  
  - `phone_number` (string, required) 
  - `email` (string, required) 
- **Response Format:**
  - **Status Code:** 200 Created
  - **Response Body:**
    ```json
    "string"
    ```

#### Login
- **Path:** `/api/users/login`
- **Method:** `POST`
- **Description:** Authenticates a user and returns a token pair.
- **Request Parameters:**
  - `username` (string, required)
  - `password` (string, required)
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
      "id": 0,
      "username": "string",
      "password": "string",
      "access_token": "string",
      "refresh_token": "string"
}
    ```

#### View Profile
- **Path:** `/api/users/profile`
- **Method:** `GET`
- **Description:** Retrieves the authenticated user's profile information.
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
      "username": "string",
      "firstname": "string",
      "lastname": "string",
      "birth_date": "2024-10-23",
      "phonenumber": "string",
      "status": "string"
    }
    ```

---

### Organizer Management

#### Apply Organizer
- **Path:** `/api/organizers/apply-organizer`
- **Method:** `POST`
- **Description:** Apply for organizer status.
- **Response Format:**
  - **Status Code:** 200 Created
  - **Response Body:**
    ```json
    {
      "id": 0,
      "organizer_name": "string",
      "email": "string"
    }
    ```

#### Delete Event
- **Path:** `/api/organizers/delete-event/{event_id}`
- **Method:** `DELETE`
- **Description:** Deletes an event created by the organizer.
- **Request Parameters:**
  - `event_id` (integer, required)
- **Response Format:**
  - **Status Code:** 204 No Content

#### Update Organizer
- **Path:** `/api/organizers/update-organizer`
- **Method:** `PUT`
- **Description:** Update organizer details.
- **Request Parameters:** *(Specify if needed)*
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
      "message": "Organizer details updated successfully."
    }
    ```

#### Revoke Organizer
- **Path:** `/api/organizers/revoke-organizer`
- **Method:** `DELETE`
- **Description:** Revoke organizer status.
- **Response Format:**
  - **Status Code:** 204 No Content

#### View Organizer
- **Path:** `/api/organizers/view-organizer`
- **Method:** `GET`
- **Description:** View details of the organizer.
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
      "id": 1,
      "username": "organizer_user"
    }
    ```

---

### Event Management

#### Create Event
- **Path:** `/api/events/create-event`
- **Method:** `POST`
- **Description:** Creates a new event.
- **Request Parameters:**
  - `organizer_id` (integer, required)
  - `event_name` (string, required)
  - `start_date_event` (string, required, format: YYYY-MM-DDTHH:MM)
  - `end_date_event` (string, required, format: YYYY-MM-DDTHH:MM)
  - `description` (string, optional)
  - `max_attendee` (integer, optional)
- **Response Format:**
  - **Status Code:** 201 Created
  - **Response Body:**
    ```json
    {
      "id": 1,
      "event_name": "Sample Event"
    }
    ```

#### Get My Events
- **Path:** `/api/events/my-events`
- **Method:** `GET`
- **Description:** Retrieves events created by the authenticated user.
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    [
      {
        "id": 1,
        "event_name": "Sample Event"
      }
    ]
    ```

#### List All Events
- **Path:** `/api/events/events`
- **Method:** `GET`
- **Description:** Lists all available events.
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    [
      {
        "id": 1,
        "event_name": "Sample Event"
      }
    ]
    ```

#### Edit Event
- **Path:** `/api/events/edit-event-{event_id}`
- **Method:** `PUT`
- **Description:** Edits an existing event.
- **Request Parameters:** *(Specify if needed)*
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    {
      "message": "Event updated successfully."
    }
    ```

---

### Ticket Management

#### List Event Tickets
- **Path:** `/api/tickets/event/{user_id}`
- **Method:** `GET`
- **Description:** Lists all tickets for events associated with a user.
- **Response Format:**
  - **Status Code:** 200 OK
  - **Response Body:**
    ```json
    [
      {
        "id": 1,
        "event_id": 1,
        "user_id": 1
      }
    ]
    ```

#### Reserve Event
- **Path:** `/api/tickets/event/{event_id}/reserve`
- **Method:** `POST`
- **Description:** Reserves a spot for a user at an event.
- **Request Parameters:**
  - `user_id` (integer, required)
- **Response Format:**
  - **Status Code:** 201 Created
  - **Response Body:**
    ```json
    {
      "message": "Successfully reserved for the event."
    }
    ```

#### Delete Ticket
- **Path:** `/api/tickets/delete-event/{ticket_id}`
- **Method:** `DELETE`
- **Description:** Deletes a reserved event ticket.
- **Response Format:**
  - **Status Code:** 204 No Content

---

### Example Requests

#### To obtain a token pair:
```bash
curl -X POST http://localhost:8000/api/token/pair \
-H "Content-Type: application/json" \
-d '{"username": "example_user", "password": "secure_password"}'
