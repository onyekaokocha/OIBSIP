# DVWA SQL Injection Notes

**Application:** Damn Vulnerable Web Application (DVWA)  
**Module:** SQL Injection  
**Purpose:** Educational testing in a local, authorized lab.

> Only test the intentionally vulnerable DVWA instance you own or have permission to use. The payloads below are test inputs; their behaviour depends on the query structure, DVWA version, database, and selected security level.

## 1. What is SQL Injection?

SQL Injection (SQLi) is a web application vulnerability that occurs when an application combines untrusted user input directly with an SQL statement. If input is not handled safely, it may change the meaning of the database query.

## 2. Payload Log

| # | Payload | Technique / purpose | What to observe |
|---|---|---|---|
| 1 | `1' OR '1'='1' #` | Attempts to add an always-true condition and comment out the remaining query. | Whether more records are returned than in a normal lookup. |
| 2 | `' OR 1=1 #` | Attempts to change the query's logical condition. | Whether the response differs from a normal lookup. |
| 3 | `1' #` | Tests how a quote and comment marker affect query parsing. | Whether the response or error changes. |
| 4 | `1 OR 1=1` | Tests a numeric input context with an always-true condition. | Whether query behaviour differs from a normal numeric ID. |
| 5 | `1'` | Tests how the application handles an unexpected quote. | Whether a different response or database error appears. |

## 3. Why the Payloads May Work

### Payload 1: `1' OR '1'='1' #`
Attempts to close a quoted value, add a condition that is always true, and comment out the remainder of the statement. If input is inserted directly into a compatible query, this can change which records are returned.

### Payload 2: `' OR 1=1 #`
Attempts to alter the query's logical condition using an always-true expression. Its effect depends on where the input is inserted into the original SQL statement.

### Payload 3: `1' #`
Tests whether the quote affects the SQL statement and whether the comment marker changes how the rest is interpreted. It may cause a changed response or a syntax error.

### Payload 4: `1 OR 1=1`
Tests a numeric query context. It attempts to add an always-true condition without using a quote. It is relevant only if the application inserts the input directly into a numeric SQL expression.

### Payload 5: `1'`
Checks whether an unexpected quote causes a different response or SQL syntax error. An error alone does not prove that data was extracted.

## 4. Data That May Be Exposed

The standard DVWA SQL Injection exercise can display records from its users table. Depending on the query and exercise, displayed fields may include:

- User ID
- First name
- Surname

Do not state that data was exposed unless it appeared in your actual test output.

### Observed Results

Complete this table using your own test results:

| Payload # | DVWA security level | Actual response / evidence | Result |
|---|---|---|---|
| 1 | [e.g. Low] | [Record what appeared; add screenshot reference] | [Not tested / No change / Changed response / Error] |
| 2 | [level] | [Record actual response] | [Not tested / No change / Changed response / Error] |
| 3 | [level] | [Record actual response] | [Not tested / No change / Changed response / Error] |
| 4 | [level] | [Record actual response] | [Not tested / No change / Changed response / Error] |
| 5 | [level] | [Record actual response] | [Not tested / No change / Changed response / Error] |

## 5. How Developers Can Fix SQL Injection

The primary defence is to use **parameterized queries (prepared statements)**. These keep SQL instructions separate from user-supplied values, so input is treated as data rather than executable SQL.

### Vulnerable PHP example

```php
$id = $_GET['id'];

$query = "SELECT first_name, last_name
          FROM users
          WHERE user_id = '$id'";

$result = mysqli_query($conn, $query);
```

The user input is concatenated directly into the SQL statement.

### Safer PHP example using a prepared statement

```php
$id = $_GET['id'];

$stmt = $conn->prepare(
    "SELECT first_name, last_name
     FROM users
     WHERE user_id = ?"
);

$stmt->bind_param("i", $id);
$stmt->execute();

$result = $stmt->get_result();
```

The `?` is a parameter placeholder. `bind_param("i", $id)` supplies the value separately and identifies it as an integer.

Additional defensive practices:

- Validate input against the expected type and format.
- Give database accounts only the permissions they need.
- Avoid displaying detailed database errors to end users.
- Keep the application, database, and dependencies updated.
- Do not rely on input filtering alone as the primary defence.

## 6. Conclusion

This DVWA exercise demonstrates how unsafe handling of user input can affect SQL query behaviour. Depending on the query and test conditions, SQL injection may expose database records or cause query errors.

Prepared statements and parameterized queries are the recommended primary defence because they separate SQL instructions from user-supplied values. Document actual responses and screenshots from the authorized lab rather than assuming a payload succeeded.

## 7. Evidence Checklist

- [ ] Screenshot of the DVWA SQL Injection module and selected security level.
- [ ] Payloads actually tested and their observed responses.
- [ ] Record of the actual database fields displayed, if any.
- [ ] Explanation of the prepared-statement defence.
- [ ] Confirmation that testing was performed only in the authorized local lab.
