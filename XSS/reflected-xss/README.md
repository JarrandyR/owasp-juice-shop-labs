# Reflected XSS — OWASP Juice Shop

## Vulnerability Type
Reflected Cross-Site Scripting (XSS)

## Affected Feature
Product search (`q` parameter)

Endpoint:
GET /rest/products/search?q=

---

## Step 1: Identify Reflection

Test input:
<b>XSS</b>

yaml
Copy code

Observed behavior:
- Input reflected in page output
- HTML tags rendered
- No sanitization applied to output

Conclusion:
- User input is reflected into the DOM
- HTML injection confirmed

---

## Step 2: Script Tag Test

Payload:
html

"<script>alert(1)</script>"


Observed behavior:

Script tag displayed as text

JavaScript did not execute

Conclusion:

Application blocks <script> tags

Filtering is present but incomplete

Step 3: Event Handler Bypass
Payload:

html
Copy code

"<img src=x onerror=alert(1)>"

Observed behavior:

Browser executed JavaScript

Alert dialog displayed (alert(1))

Conclusion:

Event handlers are not sanitized

Reflected XSS confirmed

Impact
An attacker could:

Execute arbitrary JavaScript in a victim’s browser

Steal session tokens

Perform actions on behalf of authenticated users

Deliver phishing or malware payloads

Severity: High

Mitigation
Apply context-aware output encoding

Escape user input before rendering

Use frameworks with automatic XSS protection

Implement a strict Content Security Policy (CSP)

markdown
Copy code

