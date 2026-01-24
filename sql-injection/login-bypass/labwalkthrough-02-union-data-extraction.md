UNION / Data Extraction

Step 1: Capture the Product Search request in Burp
Action (do exactly this)

In the Juice Shop browser, click the search icon (🔍) at the top right.

Type a simple search term:
apple

Press Enter.

Now go to Burp → Proxy → HTTP history and look for a request that looks like:

GET /rest/products/search?q=

<img width="863" height="472" alt="image" src="https://github.com/user-attachments/assets/8df896c8-8830-4891-8847-f6c91070db45" />
WHY THIS MATTERS
What you see	What matters
#/search?q=apple	❌ Client-side routing
/rest/products/search?q=	✅ Server-side SQL

STEP 2 — BASELINE THE SEARCH ENDPOINT (REPEATER)

Before attacking, we must learn normal behavior:

What a valid response looks like

What fields change

What stays constant

This is how you recognize exploitation when it happens.
Action (do exactly this)
1) Send the request to Repeater

In Proxy → HTTP history

Right-click the highlighted request:

GET /rest/products/search?q=


Click Send to Repeater

2) Go to Repeater

You should see the request copied over.

<img width="822" height="558" alt="image" src="https://github.com/user-attachments/assets/9930fb5a-a999-443c-9d92-c5a5e4262463" />

STEP 3 — CONFIRM SQL INJECTION (SAFE PROBE)
Goal (what this step proves)

We are testing one question only:

Does the backend treat q as part of a SQL query?

We do this by sending input that should be harmless in normal search, but meaningful in SQL.

Action (do this in Repeater)

You are already in Repeater with:

GET /rest/products/search?q=

1️⃣ Modify the query parameter ONLY

Change it to:

GET /rest/products/search?q='


That’s it.
A single quote.

2️⃣ Click Send

<img width="462" height="381" alt="image" src="https://github.com/user-attachments/assets/663286b8-8249-42eb-b326-f563b5c4cd19" />


Why this matters

Compare to baseline:

Baseline → many products returned

Single quote → zero products returned

That is a behavior change.

No error ≠ no SQL injection.

Modern apps often:

Catch SQL errors

Fail silently

Return “success” with empty results

The database query broke, but the app handled it quietly

This is still a SQL injection signal.

What we proved already (lock this in)

Your input reaches a SQL query
The query logic is affected by special characters
The app suppresses SQL errors

This means:

We must use boolean-based SQL injection next


Not UNION yet. Boolean comes first.

STEP 4 — BOOLEAN SQLi (TRUE CONDITION)
Show that you can control the query logic by making the database answer a TRUE question.

If TRUE returns data again, that’s confirmed SQL injection.

Action (do this in Repeater)

You’re on:

GET /rest/products/search?q=
Modify only the q value to:
GET /rest/products/search?q=%27%20AND%201=1-- HTTP/1.1

Very important:

No extra spaces

One space before HTTP/1.1

Everything else stays the sam

What this payload means

| Part        | Meaning                  |
| ----------- | ------------------------ |
| `%27`       | ' closes SQL string    |
| `%20AND%20` | SQL AND                  |
| `1=1`       | Always TRUE              |
| `--`        | Comments out rest of SQL |

So the backend query becomes logically:

WHERE name = '' AND 1=1 -- '


Which always evaluates TRUE.

<img width="1759" height="452" alt="image" src="https://github.com/user-attachments/assets/de6e25c3-ff3b-4d5a-b363-95ea9a1bf0a3" />

You have confirmed three things at once:

1️ SQL Injection exists

The database is trying to interpret your input as SQL.

2️ The backend is using SQLite

This matters for payload syntax later.

3️ The application is error-based injectable

It leaks raw database errors and SQL queries.


STEP 5
## Next: Boolean-Based SQLi Confirmation (TRUE vs FALSE)

## Error-Based SQL Injection Confirmation (SQLite)

By injecting a single quote followed by a logical condition, the application returns a
500 Internal Server Error and leaks raw SQLite error messages.

This confirms:

1. User input is directly concatenated into an SQL query
2. The backend database is SQLite
3. The application is vulnerable to error-based SQL injection
4. SQL syntax errors are not safely handled and are exposed to the user

At this stage, logical conditions (TRUE/FALSE) do not yet alter application behavior
because the query is syntactically broken before evaluation.


<img width="741" height="408" alt="image" src="https://github.com/user-attachments/assets/94b82881-0580-4dbb-a496-ca2195cfee64" />

STEP 6

NEXT STEP (ONE): Re-open the LIKE pattern so the query completes
Action (copy exactly into Repeater)

Replace the request line with:

GET /rest/products/search?q=%27%20AND%201=1%20AND%20%271%27=%271 HTTP/1.1

What this means

%27 closes the original '... string

AND 1=1 keeps the query logically TRUE

AND '1'='1 is a harmless condition that doesn’t require comments

No -- yet — because comments are part of what’s causing “incomplete input” in this specific query wrapper.

This is a syntax-stabilizer test: we are trying to get away from parser errors.

What to expect
If SQL becomes valid:

You should get 200 OK

Response body returns to normal JSON shape (even if data: [])

If still 500 incomplete input:

We’ll switch to block comment style next (/* */) because SQLite sometimes behaves better inside certain wrappers.

<img width="760" height="409" alt="image" src="https://github.com/user-attachments/assets/db2f8d2e-21af-4364-9296-532744809668" />

STEP 7
Boolean TRUE vs FALSE control

Now that the SQL is valid, changing logic should change results.

🔹 Step 1 — TRUE condition (baseline)

You already have this working. For clarity, this is your TRUE payload:

q=%27%20AND%201=1%20AND%20%271%27=%271


Result:

200 OK

Valid JSON

No SQL error

📌 This is your TRUE baseline

## Boolean-Based SQL Injection (Non-Exploitable)

After stabilizing the SQL syntax, multiple Boolean-based payloads were tested:

- `AND 1=1` vs `AND 1=2`
- `OR 1=1`
- Parenthesis-aware variants based on leaked SQL structure

All payloads returned identical responses.

### Conclusion
Although Boolean conditions were successfully injected into the SQL query, the structure of the `LIKE` clauses and reuse of user input prevented logical conditions from influencing the result set.

This confirms the presence of Boolean-based SQL injection, but it is not exploitable for data extraction in this context.

### Impact
Boolean-based techniques are ineffective for enumeration on this endpoint. Alternative techniques (UNION-based SQL injection) are required.

Pivot to UNION-based SQL Injection
Juice Shop is designed to be exploited with UNION on this endpoint. This is the correct progression.

Goal of the next step

Determine how many columns the original query returns.

## UNION-Based SQL Injection Attempt (Not Exploitable)

Multiple UNION-based payloads were tested after identifying the full SQL query structure.
All attempts resulted in SQLite syntax errors near the UNION keyword.

### Conclusion
The `/rest/products/search` endpoint is vulnerable to SQL injection but does not allow
UNION-based query injection in this context. This is likely due to query wrapping or
restricted SQL composition.

### Impact
- SQL injection is present
- Error-based information disclosure is possible
- UNION-based data extraction is not feasible on this endpoint
  







  



