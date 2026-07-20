# 🔐 Secure Shell (SSH) Protocol

## What is SSH?

SSH (**Secure Shell**) is a secure network protocol used to remotely access and manage another computer or server over an unsecured network.

Unlike older protocols such as **Telnet**, SSH encrypts all communication between the client and the server, protecting usernames, passwords, commands, and files from attackers.

---

# SSH is used to:

* Securely connect to remote Linux servers
* Execute commands on remote computers
* Transfer files securely
* Manage cloud servers
* Create secure tunnels (Port Forwarding)
* Encrypt communication over the Internet

---

# Why SSH is Important

* Encrypts all transmitted data
* Prevents attackers from reading network traffic
* Authenticates both users and devices
* Allows secure remote administration
* Widely used by Linux administrators, DevOps engineers, and cloud engineers

---

# How SSH Works

SSH follows these basic steps:

## Step 1 — Client Requests a Connection

The client sends a connection request to the remote server.

```
Client  ------------->  Server
```

---

## Step 2 — Server Sends Its Public Key

The server sends its public key (or certificate information) to the client.

```
Server -------------> Client
```

---

## Step 3 — Authentication

The client proves its identity by using:

* Username and password

or

* SSH public/private key authentication

---

## Step 4 — Secure Connection Established

After authentication succeeds:

* Both devices generate a shared session key.
* All communication is encrypted.

```
Encrypted Communication

Client  <===========>  Server
```

---

# Public Key Cryptography

SSH uses **asymmetric encryption**.

Each device has:

* Public Key
* Private Key

### Public Key

* Can be shared with anyone.
* Stored on the server.

### Private Key

* Kept secret.
* Stored on the client.
* Never shared.

Only the correct private key can match the public key.

---

# Symmetric Encryption

After authentication:

SSH creates a temporary **session key**.

This session key encrypts all communication because symmetric encryption is much faster than public-key encryption.

---

# Authentication Methods

## Password Authentication

The user enters:

* Username
* Password

Example:

```
ssh ali@192.168.1.10
```

---

## SSH Key Authentication

Instead of typing a password, SSH uses a public/private key pair.

Advantages:

* More secure
* Faster
* Commonly used in production servers

---

# SSH Port Forwarding (Tunneling)

SSH can securely forward traffic from one machine to another.

Example:

```
Computer A
      |
      |
Encrypted SSH Tunnel
      |
      |
Server B
      |
      |
Private Server C
```

This allows access to private services without exposing them directly to the Internet.

---

# SSH vs Telnet

| Feature        | SSH             | Telnet      |
| -------------- | --------------- | ----------- |
| Security       | Encrypted       | Plain text  |
| Authentication | Secure          | Weak        |
| Port           | 22              | 23          |
| Recommended    | Yes             | No          |
| Used Today     | Modern networks | Rarely used |

---

# SSH vs HTTPS

| SSH                      | HTTPS                     |
| ------------------------ | ------------------------- |
| Remote server management | Secure web browsing       |
| Port 22                  | Port 443                  |
| Access server terminal   | Access websites           |
| Uses public/private keys | Uses SSL/TLS certificates |

---

# SSH Default Port

SSH uses:

```
Port 22
```

Example:

```
ssh user@192.168.1.20
```

The client automatically connects to port 22 unless another port is specified.

---

# Common SSH Commands

Connect to a remote server:

```
ssh username@IP_Address
```

Example:

```
ssh ali@192.168.1.10
```

Copy a file to a server:

```
scp file.txt user@192.168.1.10:/home/user
```

Generate SSH keys:

```
ssh-keygen
```

Display the public key:

```
cat ~/.ssh/id_rsa.pub
```

---

# Practical Lab

## Objective

Learn how to establish a secure SSH connection between two Linux machines.

---

# Lab Requirements

You need:

* Ubuntu Desktop VM
* Ubuntu Server VM
* VirtualBox
* Network connectivity between both machines

---

# 🌐 Topology

```
Ubuntu Desktop
(Client)

192.168.56.101
        |
        |
     SSH Port 22
        |
        |
Ubuntu Server
(Server)

192.168.56.102
```

---

# 🎯 Lab Tasks

## Task 1 — Verify Network Connectivity

From the Desktop machine:

```
ping 192.168.56.102
```

Expected Result:

Replies are received successfully.

---

## Task 2 — Connect Using SSH

From Ubuntu Desktop:

```
ssh username@192.168.56.102
```

Example:

```
ssh ali@192.168.56.102
```

Expected Result:

```
Are you sure you want to continue connecting (yes/no)?
```

Type:

```
yes
```

Enter the server password.

---

## Task 3 — Verify Remote Access

Run:

```
hostname
```

```
pwd
```

```
whoami
```

These commands should execute on the remote Ubuntu Server.

---

## Task 4 — Exit the Remote Server

```
exit
```

Expected Result:

The SSH session closes and returns to the local Ubuntu Desktop terminal.

---

# Verification Commands

Check SSH service status:

```
sudo systemctl status ssh
```

Check listening port:

```
ss -tln
```

Verify SSH connection:

```
whoami
```

```
hostname
```

---

# 📸 Screenshots

Create this folder structure:

```
SSH-Protocol

│
├── README.md
│
└── Screenshots
      |
      ├── topology.png
      |
      ├── ping-test.png
      |
      ├── ssh-login.png
      |
      ├── remote-commands.png
      |
      └── ssh-exit.png
```

---

# Expected Result

After completing the lab:

✅ The Ubuntu Desktop connects securely to the Ubuntu Server.

✅ Communication is encrypted using SSH.

✅ Commands execute on the remote server.

✅ The SSH session closes successfully using the `exit` command.

---

# What I Learned

* What SSH is.
* Why SSH is more secure than Telnet.
* How SSH encrypts communication.
* The difference between public and private keys.
* The purpose of SSH tunneling (port forwarding).
* SSH uses TCP and port 22.
* How to connect to a remote Linux server using SSH.
* How to execute commands remotely.
* How to safely disconnect from an SSH session.

---

# Conclusion

SSH (Secure Shell) is the standard protocol for secure remote administration of Linux servers. By encrypting all communication and supporting strong authentication, SSH protects sensitive data and allows administrators to manage systems safely from anywhere over the Internet.
