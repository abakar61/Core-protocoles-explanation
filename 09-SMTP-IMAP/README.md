# 📧 Email Protocols: SMTP, POP3, and IMAP

## 📌 Overview

Email communication uses different **protocols** to send, receive, and manage messages.

The three main email protocols are:

1. **SMTP** — sends email
2. **POP3** — downloads email from the server
3. **IMAP** — synchronizes and manages email on the server

### The easiest way to remember them:

```text
SMTP  →  SEND
POP3  →  DOWNLOAD
IMAP  →  SYNCHRONIZE
```

---

# 1. What Are Email Protocols?

**Email protocols** are sets of rules that define how email messages are:

* Sent
* Received
* Stored
* Retrieved
* Managed

They allow email clients and mail servers to communicate correctly over a network.

For example:

```text
       SEND EMAIL
           │
           ▼
         SMTP
           │
           ▼
      Mail Server
           │
           │
     ┌─────┴─────┐
     ▼           ▼
   POP3         IMAP
     │           │
     ▼           ▼
  Download    Synchronize
   Email        Email
```

---

# 2. The Three Main Email Protocols

| Protocol | Full Name                        | Main Function              | Direction |
| -------- | -------------------------------- | -------------------------- | --------- |
| SMTP     | Simple Mail Transfer Protocol    | Send email                 | Outgoing  |
| POP3     | Post Office Protocol version 3   | Download email             | Incoming  |
| IMAP     | Internet Message Access Protocol | Access & synchronize email | Incoming  |

---

# 3. SMTP

## What is SMTP?

**SMTP** stands for **Simple Mail Transfer Protocol**.

Its primary purpose is to **send email messages**.

SMTP is used when:

* An email client sends an email to a mail server.
* A mail server sends an email to another mail server.

### Example

Suppose Ali sends an email to Ahmed:

```text
Ali's Email Client
        │
        │ SMTP
        ▼
   Ali's Mail Server
        │
        │ SMTP
        ▼
 Ahmed's Mail Server
        │
        ▼
   Ahmed's Mailbox
```

So:

> **SMTP = outgoing email protocol**

---

# 4. SMTP Ports

SMTP commonly uses these ports:

|     Port | Security                          | Common Use              |
| -------: | --------------------------------- | ----------------------- |
|   **25** | Plaintext / STARTTLS if supported | Server-to-server SMTP   |
|  **587** | STARTTLS                          | Secure email submission |
|  **465** | Implicit TLS/SSL                  | Secure SMTP submission  |
| **2525** | Often TLS                         | Alternative SMTP port   |

### Port 25

```text
25 → SMTP
```

Port 25 is traditionally used for SMTP mail transfer, especially **server-to-server communication**.

It is often restricted or blocked by ISPs to reduce spam and abuse.

### Port 587

```text
587 → SMTP Submission + STARTTLS
```

Port **587** is commonly used by email clients to submit outgoing email securely.

### Port 465

```text
465 → SMTP over implicit TLS
```

The connection is encrypted from the beginning.

### Port 2525

```text
2525 → Alternative SMTP port
```

It is commonly offered as an alternative when port 25 is blocked.

---

# 5. POP3

## What is POP3?

**POP3** stands for:

> **Post Office Protocol version 3**

POP3 is an **incoming email protocol** used to retrieve messages from a mail server.

The traditional POP3 model is:

```text
Mail Server
     │
     │ Download
     ▼
Your Computer
     │
     ▼
Local Email Storage
```

POP3 is designed primarily around **downloading messages to the client**.

---

# 6. How POP3 Works

Suppose you receive three emails:

```text
Mail Server
│
├── Email A
├── Email B
└── Email C
```

Your POP3 client connects:

```text
POP3 Client
     │
     │ Download messages
     ▼
Mail Server
```

The messages are downloaded to your device.

Traditionally, POP3 may then remove them from the server.

However, modern POP3 clients can usually be configured to **keep a copy on the server**.

---

# 7. POP3 Ports

|    Port | Security      | Description  |
| ------: | ------------- | ------------ |
| **110** | No encryption | Default POP3 |
| **995** | TLS/SSL       | Secure POP3  |

### Port 110

```text
110 → POP3
```

Traditional POP3 without encryption.

### Port 995

```text
995 → POP3 over TLS/SSL
```

Encrypted POP3 connection.

### Remember

```text
POP3
 ├── 110  → Unencrypted
 └── 995  → Encrypted
```

---

# 8. IMAP

## What is IMAP?

**IMAP** stands for:

> **Internet Message Access Protocol**

IMAP allows an email client to **access and manage messages directly on the mail server**.

Unlike traditional POP3, IMAP normally keeps the messages on the server.

```text
             Mail Server
          ┌───────────────┐
          │ Email A       │
          │ Email B       │
          │ Email C       │
          └───────┬───────┘
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
      Phone     Laptop    Desktop
```

All devices can access the same mailbox.

---

# 9. How IMAP Works

Suppose you read an email on your phone.

```text
Phone
  │
  │ IMAP
  ▼
Mail Server
```

The server records that the message has been read.

When you later open your email on your laptop:

```text
Laptop
  │
  │ IMAP
  ▼
Mail Server
```

The laptop can see the updated mailbox state.

This is called **synchronization**.

---

# 10. IMAP Features

IMAP allows you to:

* Read emails
* Organize emails into folders
* Delete emails
* Search messages
* Mark messages as read/unread
* Add or remove flags
* Access messages from multiple devices
* Synchronize mailbox changes

---

# 11. IMAP Ports

|    Port | Security                 | Description  |
| ------: | ------------------------ | ------------ |
| **143** | No encryption by default | Default IMAP |
| **993** | TLS/SSL                  | Secure IMAP  |

### Port 143

```text
143 → IMAP
```

Traditional IMAP without encryption.

### Port 993

```text
993 → IMAP over TLS/SSL
```

Secure/encrypted IMAP.

### Remember

```text
IMAP
 ├── 143  → Unencrypted
 └── 993  → Encrypted
```

---

# 12. SMTP vs POP3 vs IMAP

The easiest distinction is:

```text
              EMAIL
                │
        ┌───────┴────────┐
        │                │
      SEND              RECEIVE
        │                │
       SMTP          ┌────┴────┐
                     │         │
                   POP3       IMAP
                     │         │
                  Download   Sync
```

### SMTP

**Sends email.**

### POP3

**Downloads email.**

### IMAP

**Synchronizes email with the server.**

---

# 13. IMAP vs POP3

Both POP3 and IMAP are used for **incoming email**, but they work differently.

| Feature          | POP3                        | IMAP                     |
| ---------------- | --------------------------- | ------------------------ |
| Main purpose     | Download email              | Access/synchronize email |
| Messages         | Usually downloaded locally  | Usually kept on server   |
| Multiple devices | Limited                     | Excellent                |
| Synchronization  | Limited                     | Yes                      |
| Server storage   | Can reduce server usage     | Uses server storage      |
| Offline access   | Excellent after download    | Depends on client/cache  |
| Folders          | Limited compared with IMAP  | Supported                |
| Best for         | Single-device/simple access | Multiple devices         |

---

# 14. POP3 Example

Imagine you have:

```text
                    Mail Server
                         │
                    POP3 download
                         │
                         ▼
                      Laptop
```

The laptop downloads the messages.

If the messages are deleted from the server, they may no longer be available to another device.

This is why traditional POP3 is better suited to a **single primary device**.

---

# 15. IMAP Example

With IMAP:

```text
                  Mail Server
                 ┌───────────┐
                 │ Emails    │
                 │ Folders   │
                 │ Status    │
                 └─────┬─────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
        Phone        Laptop       Tablet
```

All devices communicate with the same mailbox on the server.

If you read an email on your phone, the read status can synchronize to your other devices.

---

# 16. Incoming vs Outgoing Email

This is one of the most important concepts.

### Outgoing

```text
SMTP
  ↓
Send email
```

### Incoming

```text
POP3
  ↓
Receive/download email
```

or:

```text
IMAP
  ↓
Receive/access/synchronize email
```

Therefore:

> **SMTP is primarily used for sending, while POP3 and IMAP are used for receiving/accessing email.**

---

# 17. Complete Email Flow

Suppose Ali sends an email to Ahmed.

```text
┌──────────────┐
│ Ali's Client │
└──────┬───────┘
       │
       │ SMTP
       ▼
┌────────────────┐
│ Ali's Mail     │
│ Server         │
└───────┬────────┘
        │
        │ SMTP
        ▼
┌────────────────┐
│ Ahmed's Mail   │
│ Server         │
└───────┬────────┘
        │
        │ IMAP / POP3
        ▼
┌────────────────┐
│ Ahmed's Client │
└────────────────┘
```

### Step-by-step

1. Ali writes an email.
2. Ali's email client sends it using **SMTP**.
3. Mail servers use SMTP to transfer the message.
4. The message arrives in Ahmed's mailbox.
5. Ahmed's email client accesses it using **IMAP or POP3**.

---

# 18. Email Port Cheat Sheet

## ⭐ Memorize These

```text
SMTP
├── 25   → SMTP
├── 587  → SMTP Submission / STARTTLS
├── 465  → SMTP over implicit TLS
└── 2525 → Alternative SMTP

POP3
├── 110  → POP3
└── 995  → POP3 over TLS/SSL

IMAP
├── 143  → IMAP
└── 993  → IMAP over TLS/SSL
```

### Quick memory trick

```text
SMTP → 25 / 587 / 465
POP3 → 110 / 995
IMAP → 143 / 993
```

The most commonly tested secure ports are:

```text
SMTP → 587 or 465
POP3 → 995
IMAP → 993
```

---

# 19. Encryption

Email protocols can operate with different security configurations.

### Unencrypted/default ports

```text
SMTP → 25
POP3 → 110
IMAP → 143
```

### Secure ports

```text
SMTP → 465 / 587
POP3 → 995
IMAP → 993
```

**Important:** Port numbers alone do not tell the entire story of the security configuration. For example, SMTP port 587 commonly uses **STARTTLS**, where TLS encryption is negotiated after the initial connection.

---

# 20. Important Terminology

### Mail Server

A server responsible for sending, receiving, storing, and managing email.

### Email Client

An application used to send, receive, and manage emails.

Examples include desktop and mobile mail applications.

### SMTP

**Simple Mail Transfer Protocol**

Used primarily for **sending email**.

### POP3

**Post Office Protocol version 3**

Used to **download/retrieve email** from a server.

### IMAP

**Internet Message Access Protocol**

Used to **access and synchronize email stored on a server**.

### Port

A logical communication endpoint used by network applications.

### TLS

**Transport Layer Security**

A cryptographic protocol used to secure network communication.

### SSL

**Secure Sockets Layer**

An older security protocol. Modern systems generally use TLS, although "SSL" is still commonly used when referring to secure email ports such as 993 and 995.

### Synchronization

Keeping the state of email consistent between the server and multiple devices.

---

# 21. Exam Questions and Answers

### Q1. Which protocol is used to send email?

**Answer: SMTP**

---

### Q2. Which protocols are used to receive/access email?

**Answer: POP3 and IMAP**

---

### Q3. What does SMTP stand for?

**Answer: Simple Mail Transfer Protocol**

---

### Q4. What does POP3 stand for?

**Answer: Post Office Protocol version 3**

---

### Q5. What does IMAP stand for?

**Answer: Internet Message Access Protocol**

---

### Q6. What is the default SMTP port?

**Answer: Port 25**

---

### Q7. What is the secure SMTP submission port?

**Answer: Port 587**

---

### Q8. What is the secure SMTP port using implicit TLS?

**Answer: Port 465**

---

### Q9. What is the default POP3 port?

**Answer: Port 110**

---

### Q10. What is the secure POP3 port?

**Answer: Port 995**

---

### Q11. What is the default IMAP port?

**Answer: Port 143**

---

### Q12. What is the secure IMAP port?

**Answer: Port 993**

---

### Q13. Which protocol is better for multiple devices?

**Answer: IMAP**

---

### Q14. Which protocol traditionally downloads emails to the local device?

**Answer: POP3**

---

### Q15. Which protocol keeps emails on the server and synchronizes them across devices?

**Answer: IMAP**

---

# 🧠 Final Summary

```text
                    EMAIL
                      │
          ┌───────────┴───────────┐
          │                       │
        OUTGOING                INCOMING
          │                       │
        SMTP                 ┌─────┴─────┐
          │                  POP3        IMAP
          │                   │           │
        SEND              DOWNLOAD    SYNCHRONIZE
          │                   │           │
       Port 25             Port 110    Port 143
       Port 587            Port 995    Port 993
       Port 465
```

## ⭐ The 3 Things You Must Remember

> **SMTP = Send**

> **POP3 = Download**

> **IMAP = Synchronize**

And the most important ports:

```text
SMTP → 25 / 587 / 465
POP3 → 110 / 995
IMAP → 143 / 993
```

**In one sentence:**

> **SMTP sends email, POP3 retrieves/downloads email, and IMAP accesses and synchronizes email stored on the mail server.**
