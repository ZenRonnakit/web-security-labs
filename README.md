# Web Security Labs
 
This is where I keep my notes from the PortSwigger Web Security Academy labs I've worked through. For each lab I write down how I found the bug, how I exploited it, why it happens, and how it should be fixed.
 
I'm a computer engineering student studying cybersecurity, and I'm doing these to get more hands-on experience with web application security instead of just reading about it.
 
All the testing here was done inside PortSwigger's own sandboxed labs, which are built and authorized for this kind of practice.
 
## Labs
 
| # | Lab | Vulnerability type | Write-up |
|---|-----|--------------------|----------|
| 01 | Unprotected admin functionality | Broken access control | [View](01-unprotected-admin.md) |
| 02 | SQL injection in WHERE clause allowing retrieval of hidden data | SQL injection | [View](02-sqli-where-clause.md) |
| 03 | Authentication bypass via information disclosure | Information disclosure | [View](03-auth-bypass-info-disclosure.md) |
 
More labs will be added as I go.
 
## Tools I used
 
- Burp Suite Community Edition (Proxy and Repeater)
## What each write-up has
 
- A short summary and the impact
- The steps I took, with screenshots
- Why the vulnerability happens
- How to fix it (with example code)
- What I learned from it
