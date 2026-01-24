# SQL Injection Master Lab — Auth Bypass, Data Extraction, Blind SQLi (OWASP Juice Shop)

## Scope of This Master Lab
This lab is a consolidated SQL injection walkthrough that covers:

1. **Authentication Bypass (Logic-Based SQLi)** — obtain unauthorized access by altering query logic.
2. **Data Extraction (UNION-Based SQLi)** — demonstrate how SQLi can expose sensitive database data.
3. **Blind SQL Injection (Boolean/Time-Based)** — confirm exploitation when the app does not return visible errors or data.

The goal is to document an end-to-end methodology (identify → test → exploit → verify → remediate) in a single place.

## Walkthroughs (Step-by-step)

1. [01 — Authentication Bypass (Logic-Based SQLi)](./labwalkthrough-01-auth-bypass.md)
2. [02 — Data Extraction (UNION-Based SQLi)](./labwalkthrough-02-union-data-extraction.md)-[03 — Blind SQL Injection (Boolean/Time-Based)](./labwalkthrough-03-blind-sqli.md)


SQL Injection Authentication Bypass

**Category:** Web Application Security  
**Vulnerability:** SQL Injection (Authentication Bypass)  
**Severity:** Critical  
**Tools:** Burp Suite, Browser  
**Environment:** OWASP Juice Shop (Local)


## Goal
Demonstrate how improper handling of user-controlled input in a login form can allow an attacker to bypass authentication by altering SQL query logic.

## Burp Request Classification

During testing, requests were categorized using Burp Suite highlights to separate signal from noise:

- **Red:** Authentication and authorization decision points
- **Blue:** Background or informational requests
- **Orange:** User-controlled input affecting backend logic
- **Green:** Successful exploitation or confirmed state changes

This approach helps quickly identify high-impact targets during testing.
### Baseline Authentication Test

The `/rest/user/login` endpoint was isolated in Burp Repeater to establish baseline behavior.
A login attempt with invalid credentials consistently returned HTTP 401, confirming expected authentication failure behavior.

### SQL Injection Hypothesis

The `/rest/user/login` endpoint appears to pass user-supplied `email` and `password`
directly into a SQL `WHERE` clause. If SQL syntax is accepted in these fields, it may
be possible to manipulate the query logic to force a true condition and bypass authentication.

<img width="350" height="379" alt="image" src="https://github.com/user-attachments/assets/f8ed698e-9796-482f-9116-12050d70a0e7" />

### Authentication Bypass Result

A successful SQL injection caused the application to issue a valid JWT.
Subsequent requests using this token were treated as authenticated,
confirming a complete authentication bypass.

## Mitigation & Remediation

This vulnerability exists because user-supplied input is directly incorporated
into a SQL query without proper parameterization.

To prevent SQL injection vulnerabilities of this type, the following controls
must be implemented:

### 1. Use Parameterized Queries (Prepared Statements)

User input should never be concatenated into SQL strings.
Instead, use parameterized queries where input is treated strictly as data.


**Example (secure):**
``sql
SELECT * FROM Users WHERE email = ? AND password = ?


2. Avoid Dynamic SQL for Authentication Logic

Authentication logic should never rely on dynamically constructed SQL queries.
ORMs or query builders that enforce parameterization should be used where possible.

3. Implement Server-Side Input Validation

While input validation alone is not sufficient to stop SQL injection, it should
be used to enforce expected formats (e.g., valid email syntax).

4. Apply Least-Privilege Database Permissions

The database user used by the application should not have excessive privileges.
Limiting permissions reduces impact if injection occurs.

5. Centralized Authentication Handling

Authentication logic should be isolated and standardized to reduce the likelihood
of insecure custom implementations.




## Executive Summary

A SQL injection vulnerability was identified in the authentication mechanism
of the OWASP Juice Shop application. By manipulating user-supplied input within
the login request, it was possible to bypass authentication controls entirely
and obtain a valid JSON Web Token (JWT), resulting in full unauthorized access.

This issue represents a critical risk due to complete compromise of application
authentication and authorization mechanisms.

## Skills Demonstrated

- Identification of authentication decision points
- SQL injection exploitation (logic-based)
- Burp Suite Proxy and Repeater usage
- JWT-based authentication analysis
- Vulnerability impact assessment
- Professional security documentation






### Baseline Search Behavior
The `/rest/products/search` endpoint was isolated in Burp Repeater to observe normal behavior.  
A request with an empty or benign query returns a 200 OK response containing product data in JSON format, confirming server-side database interaction.


We merged Labs 2 + 3 into one continuous exploitation flow during the search-based SQLi work.

Here’s the clean mapping 

Original Lab	What you did	Status
01 – Auth Bypass	-Login SQLi (OR 1=1)	 Completed
02 – UNION Data Extraction	-UNION attempts + SQLite errors	Completed
03 – Blind SQLi	-Boolean TRUE/FALSE + error behavior	 Completed
Search-based SQLi	-Error-based → boolean confirmation	 Completed


