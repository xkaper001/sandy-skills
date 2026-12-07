# OWASP WSTG areas, condensed

| Area | Typical checks | Usual marking |
|---|---|---|
| Information gathering | Fingerprint stack, map entry points, review robots.txt and sitemaps, find admin paths | passive on saved recon; target-facing for crawling |
| Configuration and deployment | TLS configuration, HTTP methods, security headers, default files, cloud storage exposure | target-facing, low volume |
| Identity management | Role definitions, registration and account provisioning, username enumeration | target-facing |
| Authentication | Credential transport, lockout policy, password reset, MFA bypass, remember-me | target-facing; lockout tests need permission |
| Authorisation | Horizontal and vertical access control, IDOR, path traversal | target-facing with two test accounts |
| Session management | Cookie attributes, fixation, logout, timeout, CSRF | target-facing |
| Input validation | Injection (SQL, command, template), XSS, SSRF, file upload, deserialisation | target-facing; heavy fuzzing needs permission |
| Error handling | Stack traces and verbose errors | target-facing, low volume |
| Cryptography | Weak algorithms, sensitive data in transit and at rest | mostly passive on saved responses |
| Business logic | Workflow bypass, limits, race conditions | target-facing; race tests need permission |
| Client side | DOM XSS, clickjacking, postMessage, CORS, local storage | target-facing |
| API | Schema exposure, mass assignment, rate limiting, object-level authorisation | target-facing |

Source: OWASP Web Security Testing Guide (owasp.org). This table is a planning aid, not a substitute for the guide.
