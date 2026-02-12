# The Silent Server – Backend Debugging Assignment

This project was provided as a deliberately broken authentication system.
The objective was to debug the application and restore a complete:

**login → OTP → session → JWT → protected route** flow.

---

## Assignment Goal

After implementing the fixes, a user should be able to:

1. **Login** and receive a `loginSessionId` while the OTP is printed in server logs.
2. **Verify OTP** and obtain a valid session cookie.
3. **Exchange the session** for a JWT access token.
4. **Access protected routes** using the token and receive a success flag.

---

## Tech Stack

- Node.js
- Express
- Cookie-based session handling
- JWT authentication

---

## Setup & Run

```bash
npm install
npm start
````

Server runs at:

```
http://localhost:3000
```

---

## Authentication Flow (Expected)

```
Login → OTP → Session Cookie → JWT → Protected Route
```

---

## Bug Analysis & Fixes

The application contained intentional failures across middleware execution, cookie handling, and token generation.

Below are the root causes and their resolutions.

---

### Bug 1 — Request stuck in logger middleware

**Issue:**
The logger middleware did not forward the request to the next handler, causing routes to never execute.

**Fix:**
Added `next()` after registering the `finish` event listener.

---

### Bug 2 — Cookies were not readable

**Issue:**
The `/auth/token` endpoint expected cookies, but `cookie-parser` middleware was not registered.

**Fix:**
Added:

```
app.use(cookieParser());
```

after `express.json()`.

---

### Bug 3 — Token endpoint reading wrong source

**Issue:**
The implementation attempted to read from the Authorization header, while the expected design required exchanging a **session cookie**.

**Fix:**
Read from:

```
req.cookies.session_token
```

and validated it against the stored sessions.

---

### Bug 4 — Incorrect JWT payload mapping

**Issue:**
The wrong session identifier was being embedded in the token.

**Fix:**
The payload is now derived from the validated session object.

---

### Bug 5 — Auth middleware blocked execution

**Issue:**
After successful token verification, the middleware did not call `next()`.

**Fix:**
Added `next()` after attaching the decoded user to the request.

---

### Bug 6 — OTP logging incomplete

**Issue:**
The OTP value was not clearly visible in logs, complicating verification.

**Fix:**
Improved logging to display both session ID and OTP.

---

## Validation & Proof

The complete flow was validated using the curl commands provided in the assignment.

The following are included in:

```
output.txt
```

* Login response
* OTP verification
* Session cookie usage
* JWT generation
* Protected route access
* Final unique success flag

---

## What This Assignment Demonstrates

* Understanding of Express middleware lifecycle
* Debugging request flow issues
* Cookie vs header based authentication
* JWT signing & verification
* Systematic root cause analysis
* Ability to validate APIs using network tools

---

## Task Completed By

**Amandeep Kumar Pandey**
