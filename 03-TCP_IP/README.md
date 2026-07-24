# TCP/IP Notes

A beginner-friendly summary of **TCP (Transmission Control Protocol)**, **IP (Internet Protocol)**, and the **TCP/IP Model**. These notes explain how devices communicate over networks and the Internet.

## 📚 Topics Covered

- What is TCP?
- What is IP?
- TCP vs IP
- What is TCP/IP?
- How TCP/IP Works
- TCP Three-Way Handshake
- TCP/IP Model (4 Layers)
- TCP vs UDP
- Common TCP-Based Protocols
- Why TCP/IP is Important

## 📖 Overview

### TCP (Transmission Control Protocol)
TCP is a reliable transport protocol that ensures data is delivered correctly, completely, and in the correct order. Before sending data, TCP establishes a connection between the sender and receiver.

### IP (Internet Protocol)
IP is responsible for addressing and routing data packets from the source device to the destination device across networks.

### TCP/IP
TCP and IP work together:
- **IP** finds the destination.
- **TCP** delivers the data reliably.

## 🏗 TCP/IP Model

The TCP/IP model consists of four layers:

1. **Application Layer**
   - HTTP
   - HTTPS
   - FTP
   - SMTP
   - POP3
   - IMAP
   - DNS

2. **Transport Layer**
   - TCP
   - UDP

3. **Internet Layer**
   - IP
   - ICMP
   - ARP

4. **Network Access (Link) Layer**
   - Ethernet
   - Wi-Fi
   - Physical network hardware

## 🔄 TCP Three-Way Handshake

1. SYN
2. SYN-ACK
3. ACK

This process establishes a reliable connection before data transmission begins.

## ⚖ TCP vs UDP

| TCP | UDP |
|------|-----|
| Connection-oriented | Connectionless |
| Reliable | Less reliable |
| Error checking | Minimal error checking |
| Slower | Faster |
| Ordered delivery | No guaranteed order |

## 💡 Key Points

- TCP guarantees reliable communication.
- IP provides addressing and routing.
- TCP divides data into packets and reassembles them.
- Different packets may travel different routes.
- TCP retransmits lost packets.
- UDP is commonly used for streaming, VoIP, and DNS because of its speed.

## 🎯 Learning Objectives

After studying these notes, you should understand:

- The role of TCP in networking.
- The role of IP addressing.
- The difference between TCP and UDP.
- The four layers of the TCP/IP model.
- How data travels across the Internet.

## 📚 Source

These notes were created for networking study and are based on educational material explaining TCP/IP concepts. :contentReference[oaicite:0]{index=0}

## 👨‍💻 Author

**Ali Abakar**

Networking Student | Linux Learner | Future Network Engineer

---

⭐ If these notes help you, consider starring the repository.