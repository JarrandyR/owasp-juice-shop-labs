LAB 4 — Reflected XSS (OWASP Juice Shop)


## Objective
Identify and exploit a reflected Cross-Site Scripting (XSS) vulnerability in OWASP Juice Shop, understand how user input is reflected in the response, and assess real-world risk and impact.

What XSS means (plain English)
Reflected XSS happens when:

User input is sent to the server

The server reflects it back into the response

The browser executes it as JavaScript

No database required. No SQL. This is browser-side execution.

STEP 1
Confirm Reflection (this is the key XSS step)
Why this matters

If input is not reflected, reflected XSS is impossible.

What to do

In the browser search bar, enter:

xsstest


Now look at the page, not Burp.

Ask yourself:

Do I see xsstest rendered anywhere on the page?

In headings?

In “Search results for …”?

In the DOM?

If yes → reflection exists.

## Reflection Confirmation

Action:
- Searched for the term `xsstest`

Observation:
- The input value appears in the page content

Conclusion:
- User input is reflected back to the browser
- Reflected XSS is possible if output encoding is missing

<img width="987" height="599" alt="image" src="https://github.com/user-attachments/assets/6df12571-9c34-4d6a-b307-4e3226a507a3" />

STEP 2 — Test for HTML Injection (NOT JavaScript yet)

We do not jump straight to <script>.
Senior testers probe safely first.

What to enter
<b>XSS</b>

What you’re checking

If XSS appears bold → HTML is being interpreted

If you see literal <b> → encoding exists

<img width="987" height="552" alt="image" src="https://github.com/user-attachments/assets/0676bc34-a270-4bd9-885f-3ac3bca47db5" />


## HTML Injection Test

Payload:
<b>XSS</b>

Observed Behavior:
- The word "XSS" is rendered in bold on the page
- HTML tags are interpreted by the browser

Conclusion:
- Output is not HTML-encoded
- The application is vulnerable to HTML injection
- Conditions for reflected XSS are present
STEP 3
— Controlled JavaScript execution

In the search bar, enter exactly:

<script>alert(1)</script>

What we expect

A JavaScript alert box pops up

This confirms reflected XSS with JS execution

Do not URL-encode it manually. Just paste it normally.
<img width="977" height="603" alt="image" src="https://github.com/user-attachments/assets/bd1e4536-0163-4156-8a2e-a6018cf28afe" />

## JavaScript Execution Test

Payload:
<script>alert(1)</script>

Observed Behavior:
- Payload reflected as text
- Script tag did not execute
- No JavaScript alert triggered

Conclusion:
- Application blocks <script> tags
- Input is still reflected and partially interpreted
- Indicates insufficient output encoding

Now the REAL XSS test (one step only)

We now test event-based XSS, which bypasses <script> filters.

In the search bar, paste exactly:
<img src=x onerror=alert(1)>

Why this works

No <script> tag

Uses an HTML event handler

If HTML is interpreted → JavaScript executes

What to expect
Outcome	Meaning
Alert pops	✅ Reflected XSS confirmed
No alert	Still vulnerable → different bypass

Either result is valuable.

<img width="958" height="601" alt="image" src="https://github.com/user-attachments/assets/40c55652-2d8d-430e-84f6-939a58e6c862" />

Why it worked

The app reflects user input back into the page

<script> tags were blocked ❌

BUT HTML attributes + event handlers were NOT blocked ✅

Browser tried to load src=x → failed → triggered onerror

JavaScript executed → alert(1)

Vulnerability confirmed

Reflected Cross-Site Scripting (XSS)

Specifically:

Reflected XSS via HTML attribute event handler
