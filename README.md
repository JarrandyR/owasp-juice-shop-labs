# OWASP Juice Shop — Application Security Labs

An independent application-security learning repository focused on a deliberately vulnerable training application. All testing must stay within an authorized local or hosted training environment.

## Lab areas

| Area | Repository folder | Defensive question |
| --- | --- | --- |
| Broken access control | [IDOR](IDOR) | Is authorization enforced on each requested object? |
| Cross-site scripting | [XSS](XSS) | Can untrusted input be rendered safely in the application context? |
| SQL injection | [SQL injection](sql-injection) | Does the application separate query structure from untrusted input? |

## Evidence and limitations

This repository is a lab collection, not a client penetration-test report. The folder names identify research areas; this README does not independently establish that every exercise has been reproduced, remediated, or retested.

Future case studies should record the authorized scope, expected behavior, observed behavior, defensive control and verification outcome. Remove real session tokens, identifiers and unrelated data from screenshots and transcripts.

## Reference

[OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) — deliberately vulnerable training application.
