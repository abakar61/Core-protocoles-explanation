# FTP vs SFTP: What’s the Difference?

## 📌 Overview

**FTP** and **SFTP** are protocols used to transfer files between a client computer and a server.

They allow you to:

* Connect to a server
* Browse server files
* Upload files
* Download files
* Manage files and directories

The major difference is **security**.

> 🔐 **SFTP is secure because it encrypts the connection, while traditional FTP sends information without encryption.**

---

## 1. What Is FTP?

**FTP** stands for **File Transfer Protocol**.

It uses the **client-server model** to transfer files between a client and a server.

### Basic idea

```text
┌────────────────┐             ┌────────────────┐
│   FTP Client   │             │     Server     │
│                │             │                │
│  FileZilla     │◄───────────►│   FTP Server   │
│                │             │                │
└────────────────┘             └────────────────┘
          │
          │
       FTP
```

FTP uses **two separate connections/channels**:

1. **Command channel** — used for commands such as login and directory operations.
2. **Data channel** — used to transfer files and directory information.

### ⚠️ FTP security problem

Traditional FTP does **not encrypt** the transmitted information.

For example:

```text
Username: ali
Password: MyPassword123
File: important.txt
```

An attacker who can intercept the traffic may be able to see this information.

This is known as **eavesdropping** or **packet sniffing**.

---

# 2. What Is SFTP?

**SFTP** stands for **SSH File Transfer Protocol**.

It is also commonly called **Secure File Transfer Protocol**.

SFTP provides file-transfer functionality through **SSH (Secure Shell)**.

```text
┌────────────────┐
│   SFTP Client  │
│                │
│   FileZilla    │
└───────┬────────┘
        │
        │ Encrypted SSH connection
        │
        ▼
┌────────────────┐
│     Server     │
│                │
│   SSH/SFTP     │
└────────────────┘
```

Unlike traditional FTP, SFTP uses **one secure connection**.

---

# 3. What Is SSH?

**SSH** stands for **Secure Shell**.

SSH is a **cryptographic network protocol** used to securely access and communicate with remote computers.

It provides:

* Encryption
* Authentication
* Data integrity
* Secure remote access

SFTP operates **over SSH**.

```text
             SSH
              │
       ┌──────┴──────┐
       │             │
    Remote       Secure File
    Shell         Transfer
                   (SFTP)
```

So remember:

> **SFTP = file transfer functionality provided through SSH.**

---

# 4. FTP vs SFTP

| Feature            | FTP                        | SFTP                       |
| ------------------ | -------------------------- | -------------------------- |
| Full name          | File Transfer Protocol     | SSH File Transfer Protocol |
| Security           | ❌ Not encrypted by default | ✅ Encrypted                |
| Uses SSH           | ❌ No                       | ✅ Yes                      |
| Connections        | Two channels               | One secure connection      |
| Username/password  | Yes                        | Yes                        |
| SSH keys           | ❌ No                       | ✅ Yes                      |
| Data encryption    | ❌ No                       | ✅ Yes                      |
| Command encryption | ❌ No                       | ✅ Yes                      |
| Security level     | Low                        | High                       |
| Recommended        | ❌ Generally no             | ✅ Yes                      |

---

# 5. The Most Important Difference

The most important difference is **encryption**.

### FTP

```text
Client
  │
  │  Username
  │  Password
  │  Files
  │  Commands
  │
  ▼
Server

     ❌ Information can be exposed
```

### SFTP

```text
Client
  │
  │ 🔐 Encrypted connection
  │
  │  Username
  │  Password
  │  Files
  │  Commands
  │
  ▼
Server

     ✅ Protected by encryption
```

An attacker monitoring the network should not be able to simply read the contents of the encrypted SFTP traffic.

---

# 6. FTP Uses Two Channels

Traditional FTP separates communication into two channels.

### Command channel

Used for commands such as:

```text
USER
PASS
LIST
RETR
STOR
QUIT
```

### Data channel

Used to transfer:

* Files
* Directory listings
* Other data

Conceptually:

```text
              FTP Client
                  │
          ┌───────┴────────┐
          │                │
    Command Channel    Data Channel
          │                │
          ▼                ▼
       Commands         File/Data
          │                │
          └───────┬────────┘
                  ▼
               Server
```

---

# 7. SFTP Uses One Secure Connection

SFTP operates through a single SSH connection.

```text
┌──────────────┐
│ SFTP Client  │
└──────┬───────┘
       │
       │ One encrypted SSH connection
       │
       ▼
┌──────────────┐
│    Server    │
└──────────────┘
```

This makes SFTP architecture different from traditional FTP.

---

# 8. Authentication

Both FTP and SFTP can use a username and password.

However, SFTP can also use **SSH key authentication**.

### Password authentication

```text
Client
  │
  │ Username + Password
  ▼
Server
```

### SSH key authentication

```text
Client
  │
  │ Private Key
  │
  │ 🔐 Authentication
  ▼
Server
  │
  │ Public Key
  ▼
Authentication successful
```

SSH keys are commonly preferred for automated and secure server access.

---

# 9. Example: Uploading a File

Suppose you have:

```text
website.html
```

on your computer.

You want to upload it to your web server.

### Using FTP

```text
Your Computer
      │
      │ FTP
      │
      ▼
Web Server

website.html
```

The transfer itself is not encrypted when using traditional FTP.

### Using SFTP

```text
Your Computer
      │
      │ 🔐 SFTP over SSH
      │
      ▼
Web Server

website.html
```

The connection is encrypted.

---

# 10. Why FTP Can Be Dangerous

Imagine you are connected to a server through an unsecured network.

You enter:

```text
Username: admin
Password: ********
```

With traditional FTP, credentials and transferred data can potentially be intercepted because FTP does not provide encryption by default.

An attacker performing network sniffing could potentially capture sensitive information.

This is particularly dangerous when transferring files containing:

* Passwords
* Database credentials
* Configuration files
* Private documents
* Source code
* Personal information

---

# 11. Example: WordPress

A WordPress website contains important configuration information.

For example:

```text
wp-config.php
```

This file can contain database credentials such as:

```text
Database name
Database username
Database password
Database host
```

If sensitive information is transferred over an insecure FTP connection, an attacker who intercepts the traffic could potentially obtain it.

Therefore:

> 🔐 Use SFTP when securely transferring files to a server.

---

# 12. FTP Client

You normally use an **FTP client** to connect to an FTP or SFTP server.

A popular example is:

**FileZilla**

The interface can look almost identical whether you connect using FTP or SFTP.

For example:

```text
┌─────────────────────────────────────────┐
│             FileZilla                   │
├──────────────────┬──────────────────────┤
│ Local Computer   │ Remote Server        │
│                  │                      │
│ Documents/       │ /home/ali/           │
│ website.html     │ website.html         │
│ index.html       │ index.html           │
└──────────────────┴──────────────────────┘
```

From the user's perspective, both protocols can provide similar file-management operations.

The major difference is what happens **under the hood**.

---

# 13. FTP vs SFTP Under the Hood

### FTP

```text
FTP Client
    │
    ├──── Command Connection ────► Server
    │
    └──── Data Connection ───────► Server

        ❌ No encryption
```

### SFTP

```text
SFTP Client
    │
    │
    ▼
 SSH Secure Connection
    │
    │ 🔐 Encrypted
    ▼
   Server
```

---

# 14. Important Terminology

### FTP

**File Transfer Protocol**

A protocol designed to transfer files between computers over a network.

### SFTP

**SSH File Transfer Protocol**

A secure file-transfer protocol that operates through SSH.

### SSH

**Secure Shell**

A cryptographic protocol that provides secure communication with remote systems.

### Encryption

The process of converting readable information into protected data so unauthorized people cannot easily understand it.

### Authentication

The process of verifying the identity of a user or system.

### Eavesdropping

When an attacker secretly monitors network communication.

### SSH Key

A cryptographic key pair used to authenticate an SSH/SFTP connection.

---

# 15. FTP vs SFTP: Simple Analogy

Imagine sending a valuable package.

### FTP

You put the package in a normal transparent box:

```text
📦 → 🚚 → 🏢
```

Someone monitoring the transportation could potentially see what's inside.

### SFTP

You put the package inside a locked, protected container:

```text
🔐📦 → 🚚 → 🏢
```

The communication is protected while traveling between the client and server.

---

# 16. Which One Should You Use?

In general:

```text
                Need file transfer?
                       │
                       ▼
                    SFTP
                       │
                       ▼
             🔐 Encrypted connection
```

For modern server administration, **SFTP should generally be preferred over traditional FTP** when secure file transfer is required.

---

# 17. Key Points to Remember

### FTP

* Stands for **File Transfer Protocol**
* Transfers files between client and server
* Uses separate command and data channels
* Traditional FTP is **not encrypted**
* Credentials and data can potentially be intercepted
* Generally not recommended for sensitive transfers

### SFTP

* Stands for **SSH File Transfer Protocol**
* Transfers files between client and server
* Runs over **SSH**
* Uses a single secure connection
* Encrypts the communication
* Supports password authentication
* Supports SSH key authentication
* Provides a much more secure method of file transfer

---

# 🧠 Exam Summary

If your teacher asks:

### What is FTP?

> **FTP is a protocol used to transfer files between a client and a server. Traditional FTP does not encrypt the communication.**

### What is SFTP?

> **SFTP is a secure file-transfer protocol that operates over SSH and encrypts the communication between the client and server.**

### What is the main difference?

> **FTP does not encrypt data by default, while SFTP transfers data through an encrypted SSH connection.**

### Which is more secure?

> **SFTP.**

### Why?

> **Because SFTP uses SSH to provide encryption, authentication, and data integrity.**

### Does SFTP use two separate channels like FTP?

> **No. SFTP operates through a single SSH connection.**

### Does SFTP mean "Secure FTP"?

> Not technically. **SFTP means SSH File Transfer Protocol.** It is a different protocol from FTP, even though both are used for file transfer.

---

# 🎯 Final Takeaway

```text
FTP
│
├── File Transfer Protocol
├── Two channels
├── Traditional FTP is unencrypted
└── ❌ Less secure

SFTP
│
├── SSH File Transfer Protocol
├── Runs over SSH
├── Single secure connection
├── Encrypted communication
└── ✅ More secure
```

> **FTP and SFTP perform a similar job—transferring files—but SFTP adds security by using SSH to encrypt and protect the connection.**
