---
title: "Web Security: The Basics"
description: "An introduction to the fundamental concepts of web security, including common threats, best practices, and essential tools."
pubDate: "2025-08-12"
heroImage: '../../../assets/blog/cibersecurity-basic/logo.jpg'
tags: ['security', 'web_development']
featured: false
---

## 1. Introduction

Cybersecurity is one of those topics you learn the hard way. Your users' data and their trust depend on it. In this article I'm going to go over the basics of web security, from the usual threats to the practices that save you the most trouble. I'll focus on web applications, though many of these concepts apply to other kinds of software too.

If you're in development, the Tea App case probably rings a bell. It was an app where women shared their dating experiences about men. A 4chan user didn't find some clever vulnerability: the Firebase database was completely exposed. The result? Over 70,000 women exposed, with their names, photos, and personal experiences. A total disaster that good security practices could have prevented. In this case, a properly configured database would have been enough, because it was wide open.
Cases like this are more common than we think. That's why it's worth understanding the basics.

## 2. Common Vulnerabilities

Let's start with the vulnerabilities that show up most often in web applications. These are the ones that worry me the most:

### 2.1 SQL Injection

I think we all know what SQL Injection means, but just in case: it's an attack technique that lets someone run malicious SQL code on a database through unvalidated input. If you have a login form that doesn't validate data properly, an attacker can inject SQL and reach sensitive information.

A vulnerable example would be:

```sql
SELECT * FROM users WHERE username = '$username' AND password = '$password';
```
If `$username` or `$password` contain malicious SQL code, the attacker can manipulate the query and get into the database without permission. A classic is slipping in `1=1`, which is always true.
The fix is to use **prepared statements** or an ORM (Object-Relational Mapping) that handles sanitization for you. So the query isn't built by gluing strings together.

A secure statement would be:

```sql
SELECT * FROM users WHERE username = ? AND password = ?;
```
This way the data goes in as parameters and never as part of the SQL code, so the injection doesn't work.

### 2.2 XSS (Cross-Site Scripting)

XSS is a vulnerability that lets an attacker inject malicious scripts into pages other users see. With that they can steal cookies and sessions, or redirect you to a malicious site. And it's dangerous because, with your session cookie, the attacker can impersonate you: they skip the login and get into your account without a problem.

There are several types. Stored XSS, where the script is saved on the server and runs every time someone visits the page. Reflected XSS, where the script is reflected in the URL and runs right away. And DOM-based XSS, where the script runs in the user's browser without going through the server.

For example, if a user posted a comment with a malicious script:

```html
<script>alert('Stealing data');</script>
```

That script would run in the browser of anyone who saw the comment, and their security would be compromised.

### 2.3 innerHTML vs. textContent

If you've worked with JavaScript, you've surely heard of `innerHTML` and `textContent`. The difference between them matters a lot for security:

As we said, inserting HTML without sanitizing it can lead to XSS. For example, if you use `innerHTML` to insert content into a page:

```javascript
document.getElementById('output').innerHTML = userComment;
```

If `userComment` contains malicious HTML, it will run in the user's browser and you're in trouble.

On the other hand, `textContent` treats the content as plain text, so any HTML shows up as text and doesn't run:

```javascript
document.getElementById('output').textContent = userComment;
```

This is much safer, because it prevents malicious scripts from running.
The main difference is that `innerHTML` interprets the content as HTML. If we have

```html
<div id="output"></div>
```
and then we do
```javascript
document.getElementById('output').innerHTML = '<script>alert("XSS")</script>';
```
the script will run and you'll get an alert. With `textContent`, though:
```javascript
document.getElementById('output').textContent = '<script>alert("XSS")</script>';
```
you'll see the text `<script>alert("XSS")</script>` as is, without running it. So whenever you can, use `textContent` instead of `innerHTML` and you'll save yourself a good number of XSS vulnerabilities.

## 3. Sanitization Best Practices

We've said it before: validate and sanitize input data before you process it. Some good practices:

For example, if you have a registration form, validate the email format and sanitize any text input to prevent code injection.

Also avoid concatenating HTML or SQL directly. Use sanitization functions that remove or escape dangerous characters like `<`, `>`, `&`, etc. That takes care of a good chunk of injections and XSS.

## 4. Extra Layers of Protection (Defense in Depth)

### 4.1 Content Security Policy (CSP)

CSP helps prevent XSS and other code injections. It lets you define which content sources are safe and which aren't. For example, you can allow only scripts from your own domain and block any external script. It's an extra layer that helps reduce the risk of XSS and other injection vulnerabilities.

And it also helps if the previous measures fail. CSP acts as a second line of defense: it blocks unauthorized content before it runs in the browser.

So, how do I implement it?

First, configure CSP properly on your web server. In Apache or Nginx, for example, you can add an HTTP header with your policy:

```apache
Header set Content-Security-Policy "default-src 'self'; script-src 'self' https://apis.google.com; object-src 'none';"
```

This allows scripts from the same origin and from `https://apis.google.com`, and blocks all external objects. You can also use [CSP Evaluator](https://csp-evaluator.withgoogle.com/) to check whether your policy is doing anything.

### 4.2 Secure Cookies: HttpOnly and Secure

Cookies are at the center of authentication and session management. There are two attributes you should know:

- **HttpOnly**: it prevents cookies from being accessed through JavaScript, which helps prevent XSS. If a cookie has `HttpOnly`, client-side scripts can't read it, so session theft is harder.

In other words, you can't see it from JavaScript, but the server can. The other attribute is `Secure`: the cookie is only sent over HTTPS, which protects it from "man-in-the-middle" attacks.

Example in PHP:

```php
setcookie("session", "value", [
    "httponly" => true,
    "secure" => true,
    "samesite" => "Strict", // This can have other values like Lax or None
    "expires" => time() + 3600, // In 1 hour
]);
```

Careful, not every cookie should be `HttpOnly`. If you need to read a cookie from JavaScript for some specific feature, don't mark it as `HttpOnly`. But for session or authentication cookies, it's the right thing to do.

### 4.3 Using Frameworks and Templating Engines

Modern frameworks help prevent XSS and CSRF (Cross-Site Request Forgery) with built-in security mechanisms. Many use templating engines that escape data automatically before rendering it in HTML, which reduces the risk of script injection.

To prevent XSS, for example in React:

```javascript
const userComment = "<script>alert('XSS');</script>";
return <div>{userComment}</div>; // This is safe, React escapes the content
```

So any dangerous content is escaped and doesn't run as code. That's a big advantage.

A brief explanation of CSRF:
CSRF is an attack where someone tricks an authenticated user into doing something they don't want on a web application. If the user is logged into a site and visits a malicious link, the attacker can get them to transfer money or change their password without realizing it.
To prevent it, many frameworks generate CSRF tokens that go into forms and are verified on the server. They're unique to each session and sent with every request, so the request has to come from a legitimate source and not from someone trying to trick the user.

Imagine you're on your bank's site (bank.com) with your session open. You visit a malicious site (malicious.com) that tries to transfer money to the attacker's account. The browser sends your bank's session cookies with the request, and the attacker could make the transfer without your permission.

In Laravel, for example, you can use `@csrf` to generate a CSRF token in your forms:

```blade
<form method="POST" action="/transfer">
    @csrf
    <input type="hidden" name="amount" value="100">
    <button type="submit">Transfer</button>
</form>
```

## 5. Communication and Authentication Security

### 5.1 Password Management: Hashing vs. Encryption

This is a concept that often causes confusion, I even had to look it up several times to explain it well. The difference between hashing and encryption matters a lot when you store passwords:

With hashing, data is transformed into a fixed-length value that can't be reversed. In other words, you can't get the original password out of it. If you use bcrypt or Argon2, the result is a unique hash that represents the password, but there's no way back.

```php
$hashedPassword = password_hash($password, PASSWORD_BCRYPT);
// there is no password_dehash or something similar, it's one-way
```

Encryption, on the other hand, is reversible. You encrypt data and then decrypt it to get the original information back. That's useful when you need to recover sensitive data, like forgotten passwords, but it's also a risk if the encryption keys are compromised.

For example, if you use AES to encrypt a password, you can decrypt it later if you need to:

```php
$encryptedPassword = openssl_encrypt($password, 'aes-256-cbc', $key, 0, $iv);
// To decrypt
$decryptedPassword = openssl_decrypt($encryptedPassword, 'aes-256-cbc', $key, 0, $iv);
```

So what's each one for?
Hashing is the right tool for storing passwords: you don't need the original, you only check whether the hash matches the one from the password the user typed. Encryption is for data you'll need to recover later, like sensitive information that has to be protected but accessible.

Another concept worth mentioning with hashes is "salting". Salting adds a random value (the "salt") to the password before hashing it. That protects you from dictionary attacks and rainbow tables, because even if two users have the same password, their hashes will be different thanks to the unique salt.

```php
$salt = bin2hex(random_bytes(16)); // Generate a random salt
$hashedPassword = password_hash($salt . $password, PASSWORD_BCRYPT);
```

With this, two users with the same password end up with different hashes, and brute-force attacks have a harder time. The system ends up safer.

### 5.2 Public and Private Keys (Asymmetric Cryptography)

Keys are the base of asymmetric cryptography, which is used to protect communication and authentication. Each user has a pair: a public key and a private one.

You can generate them very easily. For example, for an RSA key pair:

```bash
ssh-keygen -t rsa -b 2048 -f mykey
```

The public one can be shared without a problem. The private one stays with you. With asymmetric cryptography you encrypt with the public key and decrypt with the private one, so only the owner of the private key can read the data.

A simple comparison: a safe with two keys. Anyone can use one to lock the safe (the public one), and only you have the other to open it (the private one). So only you can see what's inside.

One thing we haven't explained is the difference between symmetric and asymmetric cryptography. In symmetric cryptography, the same key is used to encrypt and decrypt, so both parties share the same secret key. That's a problem if the key leaks. That's why asymmetric cryptography is safer: each user has their own private key and doesn't share it with anyone.

These keys are also used in protocols like SSL/TLS to protect communication between servers and clients. When you visit an HTTPS site, the server sends its public key to the browser, and the browser uses it to encrypt the data it sends. Only the server can decrypt it with its private key.

They're also used in digital signatures: the message is signed with the sender's private key and verified with their public key. That way you know the message is authentic and hasn't been touched along the way.

And finally, they're used to get into your servers securely. If you have an SSH server, you can set up key-based authentication and log in without a password. It's safer and more convenient, because you don't have to remember complex passwords.

## 6. Secure Server Configuration

### 6.1 CORS (Cross-Origin Resource Sharing)

CORS is a security mechanism that lets servers decide which domains can access their resources. By default, browsers block cross-origin requests to protect the user. But sometimes you need certain domains to access your resources.

An example of bad configuration is allowing every origin:

```http
Access-Control-Allow-Origin: *
```

With that, any site can access your resources, and if you don't control it, that's a risk. It's fine if your API is public or if you're building an application that needs resources from several domains. But if your API is private or sensitive, restrict the origins.

```http
Access-Control-Allow-Origin: https://example.com
```

Here we only allow `https://example.com` to access our resources, which is much safer. Only requests from `https://example.com` are accepted; the browser blocks the rest.

For example, if we make a fetch from another domain:

```javascript
fetch('https://api.example.com/data')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```

If CORS doesn't allow the origin making the request, the browser blocks it and throws an error in the console. It's a measure to keep malicious sites from accessing your resources without permission.

### 6.2 Minimum Permissions and Privileges

Now let's talk about minimum permissions and privileges. This isn't so much about web security, but your site has to be hosted somewhere, and the server needs to be configured properly too.
The principle of least privilege says each user or process should have only the permissions it needs to do its job. That reduces the risk of an attacker reaching sensitive resources or doing damage on the system.

First, the most common tools for managing permissions on Unix/Linux:

With `ls` you can see a file's permissions:

```bash
ls -l file.txt
```

This shows something like:

```
-rw-r--r-- 1 user group 0 Aug 10 12:00 file.txt
```

Here the permissions are split into three groups: owner, group, and others. Each group has read (r), write (w), and execute (x). In the example, the owner has read and write, the group has read, and everyone else has read too.

To change a file's permissions there's `chmod`:

```bash
chmod 644 file.txt
```

You can use octal or symbolic notation. In this case, 644 means the owner has read and write, and the group and others have read.

Each number in octal notation represents a set of permissions:
- 4: Read (r)
- 2: Write (w)
- 1: Execute (x)
- 0: No permissions

To change the owner there's `chown`:

```bash
chown user:group file.txt
```

This sets `user` as the owner and `group` as the group. It's worth checking that files and directories have the right owner and group so nobody gets in where they shouldn't.

As I said, this matters especially on web servers, where files and directories need the right permissions so an unauthorized user can't reach sensitive information or cause trouble.

Some files to be especially careful with:
- Server configuration files (like `nginx.conf` or `.htaccess`)
- Database files (like `config.php` or `database.yml`)
- Log files that may contain sensitive information
- Files with passwords or API keys like `.env` or `config.json`
- Administration or maintenance scripts that shouldn't be publicly accessible

## 7. Things to Keep in Mind

Other things to keep in mind:

- **Regular updates**: keep your software and dependencies up to date so you don't run into known vulnerabilities.
- **Hire security experts**: if your application handles sensitive data, consider hiring someone to do audits and penetration testing.
- **Continuous education**: cybersecurity doesn't sit still. You have to keep up with new threats and practices. Go to conferences, read blogs, and follow people who work in this field to learn about the vulnerabilities and defense techniques that keep coming out.
- **Package and dependency updates**: use tools like `npm audit` or `pip-audit` to find and update vulnerable dependencies. If you use GitHub, it often warns you about vulnerabilities in your dependencies and gives you a fix.
- **SSH**: we've talked about permissions and public and private keys, but SSH deserves its own section. It's the tool for administering servers securely. Use key-based authentication and disable password access. A sensible configuration also includes disabling direct root access and changing the default port (22) to a custom one, to reduce automated attacks.

## 8. Conclusion and Resources

Web security is a complex topic, and you don't learn it in an afternoon. Understanding the usual vulnerabilities, sanitizing what comes in, and using your tools well already keeps a lot of attacks away.

Some resources to keep going on your own:
- [OWASP Top 10](https://owasp.org/www-project-top-ten/): the list of the most critical vulnerabilities in web applications.
- [CSP Evaluator](https://csp-evaluator.withgoogle.com/): to evaluate how effective your Content Security Policy (CSP) is.
- [Cybersecurity course on Udemy](https://www.udemy.com/course/cybersecurity-for-beginners/): an introductory course with the basics of web security and how to protect your applications.
- [Cybersecurity course on Platzi](https://platzi.com/cursos/ciberseguridad/): a more advanced one, with defense techniques and common attacks on web applications.

If you are interested in the other side, personal privacy, I ran an OSINT audit on myself and wrote about what I found, what I deleted and what cannot be deleted: [I Ran an OSINT Audit on Myself](/en/blog/osint-de-mi-mismo).
