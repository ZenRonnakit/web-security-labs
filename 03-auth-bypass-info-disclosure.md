# Authentication Bypass via Information Disclosure

> **PortSwigger Web Security Academy** · Practitioner
> Lab: Authentication bypass via information disclosure
> https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass

---

## 1. Summary

The admin panel is only supposed to be used by "local" users. The app decides this by reading a custom HTTP header that holds the client's IP. The problem is that header can be set by the client, so I was able to send my own and pretend to be local. I used this to get into the admin panel and delete the user `carlos`.

**Impact:** Any user can reach the admin panel and delete accounts by faking a header.
**Root cause:** The app trusts a client-controllable header to make a security decision.

---

## 2. Target & Scope

- **Application:** PortSwigger lab (sandboxed, authorized to test)
- **Endpoints:** `/admin`, `/admin/delete`
- **Login:** `wiener` / `peter`
- **Goal:** Delete the user `carlos`
- **Tools:** Burp Suite Community Edition

---

## 3. Steps

### 3.1 Try the admin panel
After logging in as `wiener`, I went to `/admin`. It didn't let me in and said the admin interface is only available to local users. So the app isn't checking my role, it's checking where my request comes from.

<!-- screenshot: /admin "local users only" message -->
![Admin denied for non-local user](REPLACE_WITH_SCREENSHOT_1_URL)

*The admin panel says it's only for local users.*

### 3.2 Use TRACE to see what the server sees
I wanted to know how the server decides if I'm "local". I sent the same `/admin` request again but changed the method to `TRACE`. TRACE makes the server echo my request back exactly as it received it, including headers that were added along the way.

```
TRACE /admin HTTP/2
```

In the echoed response there was a header I never sent:

```
X-Custom-IP-Authorization: 27.130.16.159
```

That's my real IP, added by the server's infrastructure. So this is the header the app uses to check my location.

<!-- screenshot: TRACE request + response showing the header -->
![TRACE reveals X-Custom-IP-Authorization](REPLACE_WITH_SCREENSHOT_2_URL)

*TRACE echoes back the X-Custom-IP-Authorization header with my real IP.*

### 3.3 Fake the header to look local
Since the app just reads that header, I added my own version of it with a loopback IP (`127.0.0.1`, which means "this machine"). I changed the method back to `GET` and added:

```
X-Custom-IP-Authorization: 127.0.0.1
```

This time `/admin` returned `200 OK` with the full admin panel and the list of users. The app couldn't tell my fake header from a real one.

<!-- screenshot: GET /admin with the header = 200 admin panel -->
![Admin panel accessible with forged header](REPLACE_WITH_SCREENSHOT_3_URL)

*With the forged header, the admin panel loads.*

### 3.4 Delete carlos
I found the delete link in the admin page HTML and sent it with the same header still set:

```
GET /admin/delete?username=carlos HTTP/2
X-Custom-IP-Authorization: 127.0.0.1
```

The response was `302 Found`, which meant the delete worked. I kept the header because the delete endpoint is behind the same local-only check.

<!-- screenshot: delete request + 302 -->
![Delete carlos request](REPLACE_WITH_SCREENSHOT_4_URL)

*Deleting carlos with the forged header.*

### 3.5 Solved
carlos was deleted and the lab was marked solved.

<!-- screenshot: solved banner -->
![Solved](REPLACE_WITH_SCREENSHOT_5_URL)

*Lab solved.*

---

## 4. Why it happened

The app makes a security decision (are you local?) based on the `X-Custom-IP-Authorization` header. But HTTP headers can be set by the client, so the value isn't trustworthy. The server has no way to tell a header I added from one its own infrastructure added, because it just reads the text value.

```python
# Trusting a header the client can set
client_ip = request.headers.get("X-Custom-IP-Authorization")
if client_ip == "127.0.0.1":
    grant_admin_access()
```

On top of that, the `TRACE` method was enabled, which leaked the header name in the first place.

---

## 5. How to fix it

```python
# Use the real connection source, not a header
client_ip = request.remote_addr          # set by the server, not the client
if client_ip in TRUSTED_INTERNAL_IPS and user.is_admin:
    grant_admin_access()
```

Other things that would help:
- Don't use a client-controllable header for authorization on its own.
- IP checks should be an extra layer, not a replacement for real authentication.
- Disable the `TRACE` method in production, since it can leak request details.
- If the app needs the client IP behind a proxy, only trust `X-Forwarded-For` from a proxy you control, and strip any copy the client sends.

---

## 6. What I learned

I didn't know about the `TRACE` method before this lab. It's an HTTP method that makes the server send your request back to you, and that turned out to be really useful because it showed me a header the server was adding that I couldn't see normally. Without it I wouldn't have known the `X-Custom-IP-Authorization` header even existed.

The main thing I took away is that you can't trust anything the client sends for a security check. The app thought the IP header was reliable, but I can set headers myself, so I just told it I was `127.0.0.1` and it let me in. My real IP got rejected, only the local one worked. The server should really be looking at the actual connection, not a header.

It also showed me that a small leak can turn into a big problem. Just knowing the header name was enough to get full admin access.

---

*Testing was done only inside PortSwigger's sandboxed lab.*
