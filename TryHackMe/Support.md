# TryHackMe – Support

**Difficulty:** Medium  
**Target IP:** `10.129.156.246`  
**Attacker IP:** `192.168.135.167`

---

## 1. Reconnaissance – Nmap

I started by performing a full port scan with Nmap to identify the services running on the target machine.

**Command:**

```bash
nmap -sC -sV -T4 -p- 10.129.156.246
```

**Results:**

```text
22/tcp open  ssh     OpenSSH 9.6p1 Ubuntu 3ubuntu13.11 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   256 e7:27:50:0d:19:1c:64:39:aa:2e:7e:10:25:9b:83:40 (ECDSA)
|_  256 ba:5f:f5:f7:fc:34:8e:01:12:d2:15:c3:3c:4c:7b:ca (ED25519)

80/tcp open  http    Apache httpd 2.4.58 ((Ubuntu))
| http-cookie-flags:
|   /:
|     PHPSESSID:
|_      httponly flag not set
|_http-server-header: Apache/2.4.58 (Ubuntu)
|_http-title: Support Operations Panel
```

Two open ports were discovered:

- **22/tcp – SSH:** OpenSSH 9.6p1.
- **80/tcp – HTTP:** Apache 2.4.58.

I decided to investigate the web application first, as it was accessible through HTTP.

---

## 2. Web Enumeration – Gobuster

When accessing the website, I was presented with a login page.

I decided to enumerate the web server to discover potentially interesting directories and files using Gobuster.

**Command:**

```bash
gobuster dir -u http://10.129.156.246 \
-w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt \
-x php,js,bak,zip,json
```

**Results:**

```text
index.php            (Status: 200) [Size: 2591]
info.php             (Status: 200) [Size: 73321]
footer.php           (Status: 200) [Size: 1253]
skins                (Status: 301)
includes             (Status: 301)
layout               (Status: 301)
js                   (Status: 301)
api.php              (Status: 302) [--> index.php]
logout.php           (Status: 302) [--> index.php]
config.php           (Status: 200) [Size: 0]
dashboard.php        (Status: 302) [--> index.php]
```

Some interesting files were discovered:

- `api.php`
- `config.php`
- `dashboard.php`
- `info.php`

However, the API and dashboard redirected me to the login page, suggesting that authentication was required.

During my investigation, I also identified an email address displayed by the application:

```text
help@support.thm
```

I decided to investigate whether the login credentials could be recovered through password guessing.

---

## 3. Initial Access – Password Brute Force

Since I had identified a valid email address, I used Hydra to test passwords against the login form.

**Command:**

```bash
hydra -l help@support.thm \
-P /usr/share/wordlists/rockyou.txt \
10.129.156.246 \
http-post-form "/:email=^USER^&password=^PASS^:F=Invalid credentials"
```

The password was successfully identified:

```text
snoopy
```

This allowed me to authenticate to the application.

---

## 4. Privilege Escalation – Local Storage Manipulation

After logging in, I inspected the browser's developer tools, particularly the **Local Storage** section.

I discovered the following entry:

```text
isITUser = 68934a3e9455fa72420237eb05902327
```

The value looked like a potential MD5 hash because it consisted of 32 hexadecimal characters.

I decided to test whether it corresponded to a boolean value.

Using Kali Linux, I calculated the MD5 hash of `true`:

```bash
echo -n "true" | md5sum
```

I also tested `false`:

```bash
echo -n "false" | md5sum
```

The discovered hash corresponded to the MD5 hash of `false`.

This suggested that the application used this value to determine whether the current user was an IT user.

I replaced the existing Local Storage value with the MD5 hash of `true`.

After modifying this client-side value, the application granted me administrator-level access.

**Security takeaway:** Client-side storage should never be trusted to enforce authorization. Privileges must always be validated on the server side.

---

## 5. IDOR Vulnerability – Accessing User Information

Once I had gained additional privileges, I used Burp Suite to intercept and inspect HTTP requests.

During this process, I discovered an **Insecure Direct Object Reference (IDOR)** vulnerability.

By sending the following request:

```http
GET /user/1 HTTP/1.1
```

I was able to retrieve information about another user.

The response revealed that this account belonged to an administrator.

I also discovered the following email address:

```text
specialadmin@support.thm
```

This confirmed that the application did not properly restrict access to user information.

I initially attempted to brute-force the administrator's password, but without success.

I therefore continued exploring the application.

---

## 6. Local File Inclusion / Path Traversal

While investigating the application's features, I noticed that it allowed users to change the interface's color theme.

I decided to intercept the corresponding request using Burp Suite and inspect the parameters.

I discovered that the application used a URL parameter named `skin`.

By manipulating this parameter, I was able to access the application's configuration file.

**Payload:**

```text
?skin=../config
```

After inspecting the returned source code, I discovered sensitive configuration information:

```php
<?php

$MASTER_PASSWORD = 'support@110';

$SITE_VER = '1.0';
$SITE_NAME = 'support_portal';
```

The configuration file exposed the application's master password:

```text
support@110
```

I used this password to authenticate to the administrator account.

**Security takeaway:** User-controlled file paths must be properly validated. Otherwise, an attacker may be able to access sensitive files outside the intended directory.

---

## 7. First Flag – Administrator Access

After successfully authenticating as an administrator, I obtained the first flag.

```text
THM{I_AM_ADM****}
```

---

## 8. Command Injection – Obtaining the User Flag

After gaining administrator access, I noticed two additional options at the bottom of the page related to displaying the current time and date.

I decided to intercept the corresponding HTTP request using Burp Suite.

By modifying the request parameters, I noticed that the application accepted a parameter named `date`.

First, I tested the input with:

```text
sys=id
```

The application returned a message indicating that only the `date` parameter was accepted.

However, this behavior suggested that the application might be executing the supplied input as a system command without properly sanitizing it.

I then tested command chaining using a semicolon (`;`).

In Linux, a semicolon allows multiple commands to be executed sequentially.

I used the following payload:

```text
sys=date ; cat /home/ubuntu/user.txt
```

The application executed both commands, allowing me to read the user's flag.

This confirmed the presence of a **Command Injection vulnerability**.

**Security takeaway:** Never pass unsanitized user input directly to system commands. Applications should use safe APIs and strictly validate user-controlled input.

---

## 9. Second Flag – User Access

The command injection vulnerability allowed me to retrieve the second flag:

```text
THM{GOT_THE_FLA****}
```

---

## 10. Conclusion

This machine introduced several interesting web application vulnerabilities and demonstrated how multiple weaknesses can be chained together to compromise an application.

The main vulnerabilities identified during this challenge were:

| Vulnerability | Description |
|---|---|
| Weak authentication | Password guessing using Hydra |
| Insecure client-side authorization | Manipulation of Local Storage |
| IDOR | Unauthorized access to another user's information |
| Path Traversal / LFI | Access to sensitive configuration files |
| Command Injection | Execution of arbitrary system commands |

### What I learned

- How to enumerate web applications using Nmap and Gobuster.
- How to test HTTP login forms with Hydra.
- How to inspect and manipulate browser Local Storage.
- How to identify IDOR vulnerabilities using Burp Suite.
- How to investigate file path manipulation vulnerabilities.
- How to identify and exploit command injection vulnerabilities.
- Why authorization checks and input validation must be performed server-side.

**Overall, this challenge was a great opportunity to practice web penetration testing and understand how several vulnerabilities can be chained together to obtain higher privileges.**
