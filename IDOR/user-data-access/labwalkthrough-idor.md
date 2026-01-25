Lab 5 — IDOR (Insecure Direct Object Reference)
Goal (what you’re learning)

IDOR happens when an app lets a user access or modify objects they don’t own by changing an ID in a request.

Think:

User IDs

Order IDs

Basket IDs

File IDs

No auth bypass.
No hacking tricks.
Just missing authorization checks.

Step 0 — What to write at the top of your lab

Add this section to your IDOR walkthrough file:

## Objective

Identify and exploit an Insecure Direct Object Reference (IDOR) vulnerability
by accessing another user's data through predictable object identifiers.

Step 1 — Identify an object tied to a user (VERY IMPORTANT)

In Juice Shop, the shopping basket is perfect.

Action

Make sure you are logged in

Add any item to your cart


<img width="962" height="598" alt="image" src="https://github.com/user-attachments/assets/4fe2e612-94de-412a-85ec-abd151015d34" />

Why this matters:

You now have a server-side object tied to your account

Step 2 — Capture the basket request in Burp
Action

Open Burp → Proxy → HTTP history

Look for requests containing:

/basket
/rest/basket
/api/Basket


You should see something like:

GET /rest/basket/1


or

GET /rest/basket/3

<img width="743" height="587" alt="Screenshot 2026-01-24 192759" src="https://github.com/user-attachments/assets/0e2af43f-94e0-4642-a77b-a6aba93fc508" />

Step 3 — Understand what you’re seeing (this is critical)

Example request:

GET /rest/basket/3

What this means

basket = object type

3 = object ID

Server assumes:

“If you know the ID, you’re allowed to see it”

🚨 That assumption is what causes IDOR.

Step 4 — Test for IDOR (the exploit)
Action (ONLY ONE CHANGE)

Send the request to Repeater

Change the number:

/rest/basket/3  →  /rest/basket/1


(or try 2, 4, 5)

Click Send

Step 5 — Interpret the response (THIS IS THE DECISION POINT)
If you see:

Another user’s items

Different product IDs

Different quantities

IDOR CONFIRMED

If you see:

403 Forbidden

Empty response

Access denied

 Not vulnerable (good security)



<img width="755" height="565" alt="image" src="https://github.com/user-attachments/assets/5c7d82ef-a6ff-4a46-b2fe-b775bfed15b5" />

Step 6

## IDOR Discovery

The application exposes a basket endpoint using a numeric identifier:

GET /rest/basket/{id}

The server does not verify that the authenticated user owns the referenced basket.

## Exploitation

By modifying the basket ID from my own to another numeric value, I was able to
retrieve another user's shopping cart contents.

## Impact

An attacker can:
- View other users' cart contents
- Potentially modify or delete their data
- Enumerate users by iterating IDs

Severity: High

Step 7 — Mitigation

## Mitigation

- Enforce server-side authorization checks
- Validate object ownership before returning data
- Avoid exposing sequential object IDs
- Use indirect references (UUIDs)



