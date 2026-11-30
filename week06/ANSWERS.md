# Week 06 – Answers

### 1. Is DELETE still idempotent?

Yes, DELETE is still idempotent. Idempotent means repeating the same request has the same final effect on the server. The first request deletes the event, and the second request returns 404 because the event is already gone.

### 2. Which program blocks the response when CORS is not configured?

The web browser blocks the Vue app from reading the API response because the frontend and backend use different ports. CORS allows the API to tell the browser which origins are allowed. Curl can read the response because it does not enforce browser CORS rules.

### 3. Who creates EventsService, when, and how many?

NestJS creates EventsService through its dependency injection system when the application starts. It creates one shared instance by default and passes it into EventsController through the constructor. We do not need to create it manually using `new`.

### 4. Which line refuses the extra booked field?

The `forbidNonWhitelisted: true` setting in the global ValidationPipe rejects fields that are not defined in the DTO. Without this setting, `whitelist: true` would remove the extra `booked` field instead of rejecting the request. This prevents clients from setting fields that they are not allowed to control.

### 5. Why is the seat rule in BookingsService?

The seat availability rule belongs in BookingsService because it handles the booking logic and updates the event's booked seats. Keeping it on the server makes sure every client follows the same rule. Vue form validation alone is not enough because users can send requests directly to the API.