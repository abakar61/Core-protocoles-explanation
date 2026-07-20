# 🌐 HTTP vs HTTPS Web Communication

## What is HTTP?

HTTP (**Hypertext Transfer Protocol**) is a communication protocol used between a web browser (client) and a web server.

It defines how a client requests information and how a server responds.

Example:

When you open a website:

```
Browser → HTTP Request → Web Server

Web Server → HTTP Response → Browser
```

HTTP is responsible for transferring web pages, images, videos, and other resources over the internet.

---

# How HTTP Works

HTTP uses a **request-response model**.

The client sends a request, and the server sends a response.

Example:

```
Client (Browser)
       |
       |
 HTTP Request
       |
       |
Web Server
       |
       |
 HTTP Response
       |
       |
Client
```

---

# HTTP Request Methods

## GET Request

Used to request data from a server.

Example:

Opening a website:

```
GET /index.html
```

Meaning:

> "Server, send me this webpage."

---

## PUT Request

Used to send or update information on a server.

Example:

Submitting information:

```
PUT /user/profile
```

Meaning:

> "Server, update this information."

---

# HTTP Response Codes

The server responds using status codes.

Common examples:

| Code | Meaning |
|---|---|
| 200 | OK - Request successful |
| 400 | Bad Request |
| 404 | Resource not found |
| 500 | Server error |

Example:

```
HTTP/1.1 200 OK
```

Means the server successfully processed the request.

---

# What is HTTPS?

HTTPS (**Hypertext Transfer Protocol Secure**) is the secure version of HTTP.

It adds encryption and security to communication between the browser and server.

Instead of sending data as plaintext, HTTPS sends encrypted data.

Example:

HTTP:

```
Browser
   |
   |
Plaintext Data
   |
   |
Server
```

HTTPS:

```
Browser
   |
   |
Encrypted Data
   |
   |
Server
```

---

# Why HTTPS is Needed

HTTP has a security problem.

Data is sent as plaintext.

A hacker who intercepts the communication can read:

- Passwords

- Credit card information

- Personal information

HTTPS protects this information using encryption.

---

# How HTTPS Works

HTTPS uses:

- SSL/TLS certificates

- Public key encryption

- Private key encryption

- Session keys


The process:

## Step 1

User visits an HTTPS website.

Example:

```
https://example.com
```

---

## Step 2

Browser requests the server's SSL/TLS certificate.

---

## Step 3

Server sends the certificate containing:

- Server identity

- Public key

---

## Step 4

Browser verifies the certificate.

If trusted:

The browser creates a secret session key.

---

## Step 5

Browser and server use the session key to exchange encrypted data.

Now communication is secure.

---

# HTTP vs HTTPS

| Feature | HTTP | HTTPS |
|---|---|---|
| Full Name | Hypertext Transfer Protocol | Hypertext Transfer Protocol Secure |
| Security | No encryption | Encrypted communication |
| Data Format | Plaintext | Scrambled/encrypted data |
| Port Number | 80 | 443 |
| Certificate | Not required | Requires SSL/TLS certificate |
| Security Level | Low | High |
| Used Today | Older websites | Modern websites |

---

# What is SSL/TLS?

SSL/TLS are security technologies used by HTTPS.

They provide:

## Encryption

Changes readable data into unreadable data.

Example:

Before encryption:

```
Password123
```

After encryption:

```
8Fh72Kx9Pq
```

---

## Authentication

Confirms that the website is real.

Example:

The browser verifies that:

```
bank.com
```

is really the bank's server.

---

## Data Integrity

Ensures data is not changed during transmission.

---

# HTTP/1.1 vs HTTP/2 vs HTTP/3

## HTTP/1.1

- Original HTTP version

- Uses text-based communication

- Slower compared with newer versions

---

## HTTP/2

Improvements:

- Uses binary format

- Faster communication

- Allows multiple requests at the same time

---

## HTTP/3

Improvements:

- Uses QUIC protocol

- Designed for faster modern internet communication

- Better for video streaming and real-time applications

---

# Why HTTPS is Better Than HTTP

## 1. Security

HTTPS encrypts communication.

Protects:

- Passwords

- Banking information

- Personal data

---

## 2. Trust

HTTPS websites show a padlock icon:

```
🔒 https://website.com
```

Users trust secure websites more.

---

## 3. Better Performance

Modern websites use HTTPS with HTTP/2 and HTTP/3.

This improves loading speed.

---

## 4. Better Analytics

HTTPS helps websites correctly identify traffic sources.

Example:

Traffic from:

- Social media

- Advertisements

- Other websites

---

# 🌐 Practical Lab Project

## Objective

Understand the difference between HTTP and HTTPS by observing web communication.

---

# Project Requirements

You will:

- Create a simple web server

- Access a website using HTTP

- Understand HTTP requests and responses

- Configure HTTPS security concepts

- Observe ports used by HTTP and HTTPS

---

# 🎯 Project Tasks

## Task 1 — Understand HTTP Communication

Research and record:

HTTP uses:

```
Port 80
```

Communication:

```
Client → Request → Server

Server → Response → Client
```

---

## Task 2 — Test HTTP Connection

Open a browser.

Visit:

```
http://example.com
```

Observe:

- Website loading

- URL format

- Connection type

---

## Task 3 — Test HTTPS Connection

Visit:

```
https://example.com
```

Observe:

- Padlock icon

- HTTPS in URL

- Secure connection

---

## Task 4 — Compare HTTP and HTTPS

Create a table:

| HTTP | HTTPS |
|-|-|
| Port 80 | Port 443 |
| No encryption | Encryption |
| No certificate | SSL/TLS certificate |
| Less secure | More secure |

---

# 📸 Screenshots

Create a folder:

```
HTTP-HTTPS-Project

│
├── README.md
│
└── Screenshots
      |
      ├── http_example.png
      |
      ├── https_example.png
      |
      └── comparison.png
```

---

# What I Learned

- HTTP is used for communication between browsers and web servers.

- HTTP uses request and response messages.

- HTTPS is the secure version of HTTP.

- HTTPS uses SSL/TLS encryption.

- HTTP uses port 80.

- HTTPS uses port 443.

- HTTPS protects sensitive information.

- Modern websites use HTTPS for security and trust.

---

# Conclusion

HTTP made communication over the internet possible, but it does not protect user data.

HTTPS improves HTTP by adding encryption, authentication, and data integrity.

Today, HTTPS is the standard protocol used by modern websites.