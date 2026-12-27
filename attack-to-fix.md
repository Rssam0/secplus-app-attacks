# Attack to fix, one line each

| Attack | What it targets | The fix | What does not fix it |
| --- | --- | --- | --- |
| SQL injection | The database | Parameterised queries | Blocking the word "select" |
| Stored XSS | Every visitor's browser | Output encoding plus CSP | Sanitising on input only |
| Reflected XSS | The victim's browser, through a link | Output encoding of the reflected value | Hiding the parameter from the URL |
| DOM XSS | The browser, built by client-side script | Safe DOM APIs, no innerHTML with user data | Server-side filters alone |
| CSRF | The user's logged-in session | CSRF token plus SameSite cookies | Checking the Referer header only |
| Buffer overflow | Process memory | Bounds checks, memory-safe language | Antivirus |
| Directory traversal | Files outside the web root | Normalise the path, then check containment | Stripping "../" once |
| Insecure deserialization | The application runtime | Do not deserialize untrusted input; sign it | Firewall rules on the payload |
| Command injection | The operating system | Avoid the shell, pass argument arrays | Escaping a few characters by hand |
| Credential stuffing | The login page | MFA, rate limits, breached-password checks | Longer password rules alone |

## Reading the table

The right-hand column is the useful one for exams. Every wrong fix in it is a control that reduces noise without changing the underlying mistake, which is data being treated as instruction. If the question asks for the best mitigation, pick the one that removes the crossing point rather than the one that filters it.

## Where these come from

Most of these bugs are in code the developer did not write: a framework, a library, an old plugin. That is why dependency scanning and patch cadence belong next to secure coding, and why "we reviewed our own code" is only half an answer.
