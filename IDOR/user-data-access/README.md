# IDOR Lab — OWASP Juice Shop

## Overview
This lab demonstrates an **Insecure Direct Object Reference (IDOR)** vulnerability
in the OWASP Juice Shop application. The issue allows an authenticated user to
access another user's data by manipulating a numeric object identifier in the URL.

## Vulnerability Type
- Insecure Direct Object Reference (IDOR)
- OWASP Top 10: A01 – Broken Access Control

## Application
- OWASP Juice Shop (Local Docker Instance)
- Endpoint tested: `/rest/basket/{id}`

## Objective
Identify and exploit an IDOR vulnerability by accessing a basket object that does
not belong to the authenticated user.

## Methodology
1. Authenticate as a normal user
2. Add an item to the shopping cart
3. Capture the basket request using Burp Suite
4. Modify the basket ID in the request
5. Observe unauthorized access to another user's data

## Proof of Vulnerability
The application returns a `200 OK` response and exposes basket data when the object
ID is modified, without verifying ownership.

## Impact
An attacker can:
- View other users’ cart contents
- Enumerate user activity
- Potentially modify or delete data belonging to other users

Severity: **High**

## Mitigation
- Enforce server-side authorization checks
- Validate object ownership on every request
- Avoid predictable numeric identifiers
- Use indirect references (UUIDs)
- Apply least-privilege access controls

## Tools Used
- Burp Suite Community Edition
- OWASP Juice Shop
- Firefox Browser

## Notes
This vulnerability requires **no authentication bypass** — only a missing
authorization check. It is common in APIs and frequently exploited in real-world
applications.

