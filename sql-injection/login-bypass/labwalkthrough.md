STEP 1 — Understand the goal (before touching Burp)
What we are proving

User input is being inserted into a SQL query without proper protection, allowing us to change the query logic and bypass authentication.

This is logic abuse, not password guessing.

🔐 STEP 2 — Establish baseline login behavior
Action

Click Account → Login

Enter:

Email: test@test.com

Password: test123

Click Log in

Expected result

Login fails

Error message shown

No user session created

Why this matters

You must prove:

The app normally rejects invalid credentials

Any later success is due to vulnerability, not luck

<img width="960" height="494" alt="image" src="https://github.com/user-attachments/assets/fdf9b0a3-87be-4fa9-a6a5-baea1dcfb073" />

STEP 3 — Perform the login again (this creates the request)

In the Burp browser (or your current browser if proxy is confirmed):

Click Account → Login

Enter:

Email: test@test.com

Password: test123

Click Log in

Now immediately switch back to Burp → HTTP history.

STEP 4 — What you should see now (very specific)

You are looking for:

POST /rest/user/login


It will usually:

Appear right after you click Log in

Have Status 401 or 400

Have JSON request body

When you click it, you should see something like:

{
  "email": "test@test.com",
  "password": "test123"
}

<img width="789" height="464" alt="image" src="https://github.com/user-attachments/assets/2ab5e1ac-0f8e-4f5f-90ee-cf3d5c863a1b" />

STEP 4 — MOVE THE LOGIN REQUEST INTO A CONTROLLED TEST (REPEATER)
🎯 Goal of this step

We are not attacking yet.

We are doing this instead:

Take the exact login request → isolate it → understand what controls authentication.


Send the login request to Repeater

In Burp → Proxy → HTTP history:

Click one of the highlighted 🔴

POST /rest/user/login


Right-click it

Click Send to Repeater

Now switch to:

Burp → Repeater


You should see the request copied exactly.Send the login request to Repeater

In Burp → Proxy → HTTP history:

Click one of the highlighted 🔴

POST /rest/user/login


Right-click it

Click Send to Repeater

Now switch to:

Burp → Repeater


You should see the request copied exactly.

<img width="729" height="563" alt="image" src="https://github.com/user-attachments/assets/8344f69e-48e8-49a3-be59-a43937b844e9" />

Look ONLY at the request body:

{
  "email": "test@test.com",
  "password": "test123"
}

What this tells us (important)

The backend is:

Accepting raw user input

Passing it to a login handler

Very likely querying a database

This is where SQL injection lives.

You are NOT injecting yet.
You are identifying trust boundaries.

Send it once unchanged (baseline)

Click Send in Repeater without changing anything.

You should see a response like:

401 Unauthorized

Message indicating invalid credentials

<img width="733" height="541" alt="image" src="https://github.com/user-attachments/assets/d537f765-5c9c-46ff-a24f-9bbe7491b827" />

Why this baseline is critical (retention)

This establishes:

What normal failure looks like

Response structure

Error behavior

Later, when behavior changes, you’ll recognize it instantly.

STEP 5 — FORM THE SQL INJECTION HYPOTHESIS (NO ATTACK YET)
Understand what the backend is probably doing with your input.

If you don’t understand this, payloads are just memorization.

Understand what the backend is probably doing with your input.

If you don’t understand this, payloads are just memorization.

5.1 What the backend is likely doing (mental model)

When you send this:

{
  "email": "test@test.com",
  "password": "test123"
}


The backend likely runs logic equivalent to:

SELECT * FROM Users
WHERE email = 'test@test.com'
AND password = 'test123';


Important things to notice:

Your input is wrapped in quotes

Your input is part of a WHERE clause

SQL logic decides true or false

👉 If the WHERE clause becomes true, login succeeds.


What SQL injection actually means here

SQL injection is not “breaking in”.

It is:

Making the WHERE clause evaluate to true regardless of credentials.

That’s it.

<img width="381" height="346" alt="image" src="https://github.com/user-attachments/assets/23a93a86-b647-4fbd-94fa-0ecb63378908" />

STEP 7 — CONFIRM THE BYPASS (PROOF, NOT ASSUMPTION)
7.1 Mark the success in Burp (visual discipline)

In Proxy → HTTP history or Repeater:

Highlight the successful POST /rest/user/login in 🟢 GREEN.

Why: Green = state change confirmed. Reviewers can spot the win instantly.

<img width="757" height="468" alt="image" src="https://github.com/user-attachments/assets/62555ee2-5832-4124-b7e6-543a283e6eaf" />

Prove identity with /rest/user/whoami

We don’t trust tokens—we verify identity.

Action

Go back to Proxy → HTTP history

Find the next:

GET /rest/user/whoami


Click it and inspect the Response.

You should see a logged-in user (often admin).

Why this matters

Confirms the token is accepted by the backend

Confirms authorization context, not just a response trick

<img width="752" height="307" alt="image" src="https://github.com/user-attachments/assets/6f513fd4-6a5c-4d2a-9377-7dd03537ec8a" />

STEP 8 — UNDERSTAND WHAT YOU JUST STOLE (JWT 101)

In the successful login response you saw:

"authentication": {
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}

What this token is

JWT (JSON Web Token)

Proves identity on every future request

Stored client-side (usually localStorage)

Why SQLi mattered

You bypassed the database check

App issued a valid JWT

Backend now trusts you

STEP 9 — CLEAN REPRO STEPS (THIS IS WHAT MAKES IT SHAREABLE)

Create this section in README.md exactly:

## Reproduction Steps

1. Navigate to `/rest/user/login`
2. Send a POST request with JSON body:
   ```json
   {
     "email": "' OR 1=1--",
     "password": "test123"
   }


Observe HTTP 200 response containing authentication token

Request /rest/user/whoami to confirm authenticated context


This makes your lab:
- Reproducible
- Reviewable
- Interview-ready

---

# STEP 10 — RISK & IMPACT (THINK LIKE A CONSULTANT)

Add this:

```md
## Impact

This vulnerability allows unauthenticated attackers to bypass login controls
and gain full access to user accounts, including administrative privileges.
This represents a critical authentication bypass with complete compromise
of application security.












