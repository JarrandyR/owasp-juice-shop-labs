
# SQL Injection – Authentication Bypass (OWASP Juice Shop)

## Goal
Understand how user-controlled input in a login form can alter backend SQL logic and bypass authentication without valid credentials.

## Why this matters
Authentication is a single point of failure. If input reaches a database query without proper parameterization, an attacker can change the logic of the query rather than guessing passwords.
