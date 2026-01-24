# owasp-juice-shop-labs

# SQL Injection – Authentication Bypass  
**Application:** OWASP Juice Shop

## Goal
Demonstrate how improper handling of user-controlled input in a login form can allow an attacker to bypass authentication by altering SQL query logic.

## Environment
- OWASP Juice Shop (Docker, local)
- Kali Linux
- Burp Suite Community Edition

## Vulnerability Type
- SQL Injection
- Authentication Bypass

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

