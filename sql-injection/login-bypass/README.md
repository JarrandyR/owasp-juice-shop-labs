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





