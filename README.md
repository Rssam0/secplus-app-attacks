# Five attacks, three lines each

Security+ (SY0-701) notes, day 33. Application attacks, each written the same way: what the attacker sends, what the code did wrong, and what actually closes it. Everything here is made up for teaching, and the strings are placeholders rather than working payloads.

## 1. SQL injection

Sends: a quote character in a form field that gets pasted straight into a database query, so the query ends early and the rest of the field is read as SQL.

What went wrong: the application built the query by joining strings, so data was allowed to become code.

Closes it: parameterised queries, where the value is bound to a placeholder and can never be parsed as syntax. Input validation helps, hand-written escaping is fragile, and a web application firewall is a backstop rather than the fix.

## 2. Cross-site scripting

Sends: a comment containing a script tag, which the site stores and shows to the next visitor.

What went wrong: user text was written into the page without encoding, so the browser ran it as code in the site's own context.

Closes it: output encoding at the point where the data is rendered, a Content-Security-Policy that refuses inline script, and HttpOnly cookies so a script cannot read the session cookie. Three kinds: stored (saved on the server), reflected (bounced back through a link), and DOM (built by client-side JavaScript from something it should not trust).

## 3. Cross-site request forgery

Sends: a page on another site that quietly submits a form to yours while the victim still has a session open.

What went wrong: browsers send cookies with requests automatically, and the server accepted a request that carried no proof the user meant to make it.

Closes it: a CSRF token tied to the session, SameSite cookie attributes, and re-authentication for anything that matters, such as changing a password or a payout account.

## 4. Buffer overflow

Sends: input longer than the fixed space the program reserved, overwriting whatever sat next to it in memory.

What went wrong: the code trusted a length it never checked, in a language where that is fatal.

Closes it: bounds checking and safer string functions, memory-safe languages for new code, and compiler or OS protections (stack canaries, ASLR, DEP) that make an overflow much harder to turn into control of the program.

## 5. Directory traversal

Sends: a file name full of dot-dot sequences, aiming to walk out of the folder the application meant to serve.

What went wrong: the requested name was joined onto a base folder without normalising the result and checking where it landed.

Closes it: resolve the full path, then confirm it is still inside the allowed directory; allowlist the files that may be requested; and run the service with the least privilege, so one bad read cannot become more than that.

## The pattern behind all five

Every one is the same mistake in a different costume: data crossed into a place where it is treated as an instruction. SQL syntax, HTML, a file path, a memory address, an HTTP request the user never made. Write that sentence in an exam answer and the specific mitigation usually follows from it.

## Mitigations that keep coming up

- Input validation with allowlists, at the boundary where data arrives.
- Output encoding matched to the destination: HTML, an attribute, a URL, JavaScript.
- Parameterised queries and safe APIs instead of string building.
- Least privilege for the application's database account, its file permissions and its service account.
- Secure code review plus a dependency check, since most of the code in any app is somebody else's.
- Patching the framework, because the injection bug is usually already fixed upstream.

## The exam angle

- XSS is about the user's browser, CSRF is about the user's session, SQL injection is about the database.
- Stored, reflected and DOM XSS differ in where the payload lives, not in what it does.
- For SQL injection the structural fix beats input filtering, which is why parameterised queries are the answer.
- Memory safety is the only real fix for an overflow; compiler and OS protections reduce the damage.

---

The payloads, the form, the comment and the buffer size above are made up to show the shape of each attack. The attack names, the three XSS types and the mitigations are the real ones.
