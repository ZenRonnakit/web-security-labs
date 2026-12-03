# Unprotected Admin Functionality (Broken Access Control)

> **PortSwigger Web Security Academy** · Apprentice
> Lab: Unprotected admin functionality
> https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality

---

## 1. Summary

The site has an admin panel that isn't protected by any login or permission check. If you know the URL, you can open it and delete users. I used it to delete the user `carlos` and solve the lab.

**Impact:** Anyone can reach admin functions and delete accounts.
**Root cause:** The admin page is just hidden, not actually access-controlled.

---

## 2. Target & Scope

- **Application:** PortSwigger lab (sandboxed, authorized to test)
- **Endpoints:** `/administrator-panel` and `/administrator-panel/delete`
- **Goal:** Delete the user `carlos`
- **Tools:** Burp Suite Community Edition

---

## 3. Steps

### 3.1 Looking at the site normally

First I just browsed the site as a normal user. The only links are `Home` and `My account` — there's no link to any admin page anywhere.

<img width="1762" height="939" alt="Screenshot 2026-12-01 223756" src="https://github.com/user-attachments/assets/db125cc7-766c-4362-b119-b5d02cda717f" />

_The shop as a normal user. No admin link._

### 3.2 Finding the admin path with robots.txt

I checked `/robots.txt` to see if anything was listed there. It had the admin path in it:

```
GET /robots.txt HTTP/2
```

```
User-agent: *
Disallow: /administrator-panel
```

So the file that's supposed to hide the page from search engines actually told me where the admin panel is.

<img width="799" height="420" alt="Screenshot 2026-12-01 224526" src="https://github.com/user-attachments/assets/32f511d6-2957-4216-b2e1-130d9272b650" />

_robots.txt lists /administrator-panel._

### 3.3 Opening the admin panel

I went straight to `/administrator-panel` in the browser. It loaded the full admin page with a list of users and a Delete link next to each one. I wasn't logged in as an admin and nothing stopped me.

<img width="1762" height="938" alt="Screenshot 2026-12-01 225419" src="https://github.com/user-attachments/assets/4a9e31b9-41a1-4f79-90f3-641afcbf743e" />

_The admin panel opens with no login or permission check._

### 3.4 Deleting carlos

I clicked Delete next to `carlos`. In Burp I could see the request it sent:

```
GET /administrator-panel/delete?username=carlos HTTP/2
```

The response was `302 Found` back to the admin panel, which meant it worked.

<img width="799" height="420" alt="Screenshot 2026-12-01 225533" src="https://github.com/user-attachments/assets/179aba95-a94a-4586-b2bf-858851a5ba26" />

_The delete request and the 302 response._

### 3.5 Solved

The user carlos was removed, and the lab showed as solved.

<img width="1763" height="914" alt="Screenshot 2026-12-01 225629" src="https://github.com/user-attachments/assets/95f328f7-3b8b-4c3c-a6c8-fa8b5fe15099" />

_"User deleted successfully" and the lab is solved._

---

## 4. Why it happened

The server never checks who is making the request or whether they're allowed to use the admin panel. It just assumes nobody will find the page because there's no link to it. But the path is fixed and robots.txt gives it away.

Roughly, the vulnerable code does something like this:

```python
# No check for who the user is or whether they're an admin
@app.get("/administrator-panel")
def admin_panel():
    return render_admin_panel()

@app.get("/administrator-panel/delete")
def delete_user(username):
    db.delete_user(username)
    return redirect("/administrator-panel")
```

No step asks "is this person an admin?" before showing the page or deleting a user.

---

## 5. How to fix it

The server should check the user's role before letting them use any admin function:

```python
@app.get("/administrator-panel")
@login_required
def admin_panel():
    if not current_user.is_admin:
        abort(403)
    return render_admin_panel()

@app.post("/administrator-panel/delete")
@login_required
def delete_user(username):
    if not current_user.is_admin:
        abort(403)
    db.delete_user(username)
    return redirect("/administrator-panel")
```

A few other things that would help:

- Don't rely on a page being "hidden" — assume people can find any URL.
- Don't put admin paths in robots.txt, since it just advertises them.
- Use POST for actions that change data (like delete), not GET.
- Add CSRF protection (such as a token) to state-changing actions, so they can't be triggered from another site.

---

## 6. What I learned

Before this lab I didn't really know what `robots.txt` was. I found out it's a file that tells web crawlers like Google which pages not to show in search results, so developers use it to keep some pages out of search.

But the thing is, it doesn't actually block anyone. It just asks crawlers nicely to skip the page. Anyone can go to `/robots.txt` and read the whole list. So in this lab it didn't hide the admin panel at all, it basically told me where it was.

That's when it made sense to me that hiding a page isn't the same as protecting it. The admin panel had no login or role check, it just counted on people not knowing the link. Once I had the path from robots.txt, there was nothing stopping me from deleting carlos. To actually protect it, the server needs a proper check to see if you're an admin, not just a hidden link.

---

_Testing was done only inside PortSwigger's sandboxed lab._
