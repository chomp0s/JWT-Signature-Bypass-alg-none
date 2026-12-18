# 🔓 JWT Signature Bypass `alg: none` 

PoC for a JWT authentication bypass via the `none` algorithm, allowing privilege escalation to an administrator account without knowing the signing secret.

## 🎯 Vulnerability Details

* **Target Application:** OWASP Juice Shop
* **Vulnerability Type:** Improper Verification of Cryptographic Signature / Authentication Bypass
* **Severity:** 🟠high
* **CWE:** [CWE-347](https://cwe.mitre.org/data/definitions/347.html)
* **OWASP Top 10:** A07:2025 – Authentication Failures

## 📝 Description

The server trusts the `alg` header from the JWT and accepts unsigned tokens with `"alg": "none"`. By crafting a token with an admin payload and an empty signature, an attacker can impersonate an administrator.
