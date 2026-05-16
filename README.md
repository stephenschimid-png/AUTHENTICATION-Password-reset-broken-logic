# Authentication Vulnerability: Password Reset Broken Logic

## Lab Overview

This lab demonstrates a critical authentication vulnerability in the password reset functionality of a web application. The flaw allows an attacker to reset another user's password by manipulating user-controlled parameters during the reset process.

The vulnerable logic occurs because the application validates the reset token but fails to securely bind that token to the correct user account.

---

# Lab Information

* **Lab Title:** Password reset broken logic
* **Platform:** PortSwigger Web Security Academy
* **Category:** Authentication Vulnerabilities
* **Difficulty:** Practitioner
* **Victim Username:** `carlos`
* **Attacker Credentials:** `wiener:peter`

---

# Objective

Reset Carlos's password and gain access to his account page.

---

# Tools Used

* Burp Suite Community Edition
* Firefox Browser
* Kali Linux

---

# Vulnerability Explanation

The application generates a valid password reset token for the attacker's account but does not properly verify that the token belongs to the same user specified in the password reset request.

This creates a logic flaw where:

1. A legitimate reset token is generated.
2. The attacker intercepts the password reset request.
3. The attacker changes the username parameter.
4. The server accepts the request without validating token ownership.

Impact:

* Full account takeover
* Unauthorized password reset
* Authentication bypass

---

# Step-by-Step Exploitation

## Step 1 — Login to the Application

Login using the provided attacker credentials:

```text
Username: wiener
Password: peter
```

---

## Step 2 — Navigate to Forgot Password

Open the password reset functionality.

Submit the username:

```text
wiener
```

---

## Step 3 — Access the Email Client

The lab provides access to an email client.

Open the reset email and click the password reset link.

---

## Step 4 — Intercept the Password Reset Request

Enable interception in Burp Suite.

Submit a new password for the Wiener account.

The intercepted request looked similar to:

```http
POST /forgot-password?temp-forgot-password-token=TOKEN

username=wiener
new-password-1=test123
new-password-2=test123
```

---

## Step 5 — Modify the Username Parameter

Change:

```text
username=wiener
```

To:

```text
username=carlos
```

Do not modify the reset token.

---

## Step 6 — Forward the Request

Forward the modified request.

The server incorrectly accepted the request and reset Carlos's password.

---

## Step 7 — Login as Carlos

Login using:

```text
Username: carlos
Password: test123
```

Successfully accessing the My Account page solved the lab.

---

# Evidence

## Screenshot

Place the following screenshot inside the repository:

```text
Screenshot_2026-05-16_01-31-27.png
```

Suggested folder structure:

```text
AUTHENTICATION-Password-reset-broken-logic/
│
├── README.md
└── images/
    └── Screenshot_2026-05-16_01-31-27.png
```

---

# Root Cause Analysis

The application trusted a user-controlled parameter during the password reset process.

The reset token was validated independently from the username parameter.

The server failed to enforce:

```text
Reset token ↔ User binding
```

This allowed attackers to reuse a valid token for another account.

---

# Security Impact

This vulnerability can lead to:

* Full account compromise
* Unauthorized password changes
* Privilege escalation
* Data theft
* Persistent unauthorized access

In real-world applications, this could expose:

* Banking accounts
* Corporate portals
* Email accounts
* Cloud dashboards
* Customer management systems

---

# Prevention and Mitigation

## 1. Bind Reset Tokens to Specific Users

The server must verify that the reset token belongs to the same account being modified.

---

## 2. Use Cryptographically Secure Tokens

Generate:

* Random
* Unique
* High entropy

reset tokens.

---

## 3. Remove User-Controlled Identity Parameters

Avoid trusting:

```text
username
email
user_id
```

from client requests during password reset.

---

## 4. Expire Reset Tokens Quickly

Use short expiration windows.

Example:

```text
5–15 minutes
```

---

## 5. Invalidate Tokens After Use

Reset tokens should be single-use only.

---

## 6. Log and Monitor Reset Activity

Monitor:

* Multiple reset attempts
* Suspicious IPs
* Account takeover indicators

---

# Key Takeaways

* Password reset functionality is part of the authentication system.
* Hidden fields and parameters should never be trusted.
* Authentication logic flaws can be more dangerous than technical exploits.
* Proper authorization checks are critical during recovery workflows.

---

        STEPHEN OKINDO
