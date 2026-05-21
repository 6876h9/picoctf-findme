# picoCTF 2023 — findme

| Field       | Detail                        |
|-------------|-------------------------------|
| Category    | Web Exploitation              |
| Difficulty  | Medium                        |
| Points      | 100                           |
| Author      | Geoffrey Njogu                |
| Flag        | `picoCTF{proxies_al_the_way_d1c0b112}` |

---

## Challenge Description

> Help us test the form by submitting the username as `test` and password as `test!`

**Hint:** any redirections?

---

## Vulnerability

The login endpoint at `/login` issues two sequential **302 redirects** before
landing on the `/home` page. Each redirect URL contains an `id` query parameter
whose value is a **base64-encoded fragment** of the flag. A standard browser
follows redirects automatically, so both fragments are invisible to a casual
user. Intercepting the redirect chain with Burp Suite or disabling automatic
redirect-following in a script exposes both encoded fragments.

---

## Methodology

### Step 1 — Launch the instance and open Burp Suite

Navigate to the challenge on picoCTF, launch the instance, and configure your
browser to proxy traffic through Burp Suite (default: `127.0.0.1:8080`).

### Step 2 — Submit credentials and intercept

Submit `username=test` and `password=test!` at the login form. In Burp Suite,
enable **Intercept** and forward the POST request.

**POST /login**
```
POST /login HTTP/1.1
Host: saturn.picoctf.net:64599
Content-Type: application/x-www-form-urlencoded

username=test&password=test%21
```

![Login request captured in Burp Suite](screenshots/02_login_request.png)

### Step 3 — Observe the first redirect

The server responds with `302 Found`. The `Location` header contains:

```
/next-page/id=cGljb0NURntwcm94aWVzX2Fs
```

![First redirect response in Burp Suite](screenshots/03_redirect_response.png)

Forward the request. A second `302` is issued with:

```
/next-page/id=bF90aGVfd2F5X2QxYzBiMTEyfQ==
```

### Step 4 — Decode both base64 fragments

Concatenate the two `id` values and decode from base64.

**Fragment 1:** `cGljb0NURntwcm94aWVzX2Fs`  
**Fragment 2:** `bF90aGVfd2F5X2QxYzBiMTEyfQ==`

Decoded individually and concatenated:

```
picoCTF{proxies_al  +  _the_way_d1c0b112}
```

**CyberChef — Fragment 2 decode:**

![CyberChef decoding fragment 2](screenshots/04_cyberchef_decode_part2.png)

**CyberChef — Fragment 1 decode:**

![CyberChef decoding fragment 1](screenshots/05_cyberchef_decode_part1.png)

### Step 5 — Submit the flag

```
picoCTF{proxies_al_the_way_d1c0b112}
```

---

## Automated Exploit

A Python script is provided that performs the entire attack without a browser or
Burp Suite by disabling automatic redirect-following in `requests`.

```bash
cd exploit
python3 solve.py saturn.picoctf.net <port>
```

**Expected output:**

```
[*] Redirect -> /next-page/id=cGljb0NURntwcm94aWVzX2Fs
[+] Decoded fragment: picoCTF{proxies_al
[*] Redirect -> /next-page/id=bF90aGVfd2F5X2QxYzBiMTEyfQ==
[+] Decoded fragment: _the_way_d1c0b112}

[+] FLAG: picoCTF{proxies_al_the_way_d1c0b112}
```

---

## Challenge Screenshot

![Challenge description on picoCTF](screenshots/01_challenge_description.png)

---

## Key Takeaway

Always inspect the full HTTP redirect chain of a web application — not just the
final destination. Sensitive data is frequently embedded in intermediate
`Location` headers that browsers silently discard.

---

*Writeup by [6876h9](https://github.com/6876h9)*
