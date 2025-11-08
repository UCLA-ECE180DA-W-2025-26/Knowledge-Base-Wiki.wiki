# Introduction
The world has become filled with internet connectivity, and it's important for network links to be protected from cybersecurity attacks. The Secure Shell (SSH) protocol is a cryptographic method that allows users to operate services over an unsecured network, such as the internet. It was developed to replace legacy protocols that were vulnerable to malicious attacks. SSH provides confidentiality, integrity, and authentication for data packet transmission between a client and a server so that a user can access a remote system securely. It achieves authentication and encryption through the use of cryptography. The protocol has become an important mechanism for system administration, software development, and computing environments. For instance, the SSH protocol is used to administer various kinds of machines, such as a server that runs websites. Oftentimes, users have to enter a username or password to gain access and perform work. With a secure connection, an unknown attacker cannot access these credentials and use them maliciously.
# Historical Background
The SSH protocol was created in 1995 by Tatu Ylönen. At the time, Telnet and rlogin were widely used for remote system management, but they transmitted data, including passwords, in plaintext. This made them vulnerable to packet sniffing and other forms of interception. SSH was designed to address these vulnerabilities by introducing strong encryption and authentication mechanisms. The first version, SSH-1, quickly gained popularity, but it had several security flaws. SSH-2, released in 2006 and standardized by the Internet Engineering Task Force (IETF), improved upon its predecessor by separating the transport, authentication, and connection layers, and it remains the dominant version used today. Over time, SSH has evolved into a foundation for secure automation and remote administration across nearly all operating systems. It supports a wide range of encryption algorithms and is used in various software tools, such as Git for secure code collaboration and Ansible for remote configuration management. Its continued relevance highlights its adaptability to modern cryptographic standards and network requirements.
<p align="center">
  <img src="https://github.com/user-attachments/assets/a9b044f7-b618-4efe-9f16-49311461be65"
       alt="Screenshot 2025-11-07 at 22 09 39" width="773" height="400">
  <br>
  <span style="color:gray;"><i>Figure 1. SSH packet capture showing encrypted communication.</i></span>
</p>

# SSH Architecture and Components
The SSH protocol is built upon the following three-layered architecture:
## Transport Layer
The transport layer establishes a secure channel between the client and the server and handles key exchange, encryption, and data integrity. The process begins with a key exchange algorithm, which is typically the [Diffie-Hellman](https://www.geeksforgeeks.org/computer-networks/diffie-hellman-key-exchange-and-perfect-forward-secrecy/)–or its Elliptic Curve variant–Key Exchange. A shared session key is successfully negotiated over an insecure channel from the algorithm. Afterwards, symmetric encryption algorithms (such as the Advanced Encryption Standard) encrypt all subsequent communication with the session key. To ensure data integrity, cryptographic hash functions, like [SHA-256](https://www.movable-type.co.uk/scripts/sha256.html), generate message authentication codes (MACs) to detect tampering. Eventually, modern implementations of SSH began to support algorithms like [ChaCha20-Poly1305](https://datatracker.ietf.org/doc/html/rfc7539), which provide both encryption and authentication in one efficient operation. Lastly, compression is another optional feature handled by the transport layer to improve data throughput without compromising security.
## Authentication Layer
After the transport layer, the authentication layer verifies the client's identity. The SSH protocol supports multiple authentication methods, which include password-based, host-based, and public key authentication. In the case of public key authentication, the client proves its identity by signing a block of data–called a challenge–using its private key, and the server verifies the signature using the client's public key. This allows the server to authenticate or reject a login attempt. Additionally, the authentication layer supports multi-factor authentication (MFA) extensions that combine password and key-based methods for enhanced security. Public key authentication is favored in enterprise systems because it eliminates password transmission and can integrate with certificate authorities for centralized key management.
## Connection Layer
Once authentication is complete, the connection layer establishes multiple channels to carry all the data exchanged between the client and server. Each channel operates independently, allowing SSH to multiplex different types of traffic over a single secure connection. In essence, it combines several channels into one tunnel while keeping them separately organized so none interfere with each other. These channels can include interactive shell sessions, secure file transfers (using [Secure File Transfer Protocol](https://aws.amazon.com/what-is/sftp/)), and port forwarding. Port forwarding, sometimes called SSH tunneling, is particularly powerful—it allows users to securely transmit non-SSH traffic, such as web or database connections, through the encrypted SSH tunnel. This capability makes SSH an essential tool for secure access to internal networks and cloud environments.
<p align="center">
  <img src="https://github.com/user-attachments/assets/87c97e35-2947-4428-a45c-0965185ae8cc" width="773" height="300"/>
  <br>
  <span style="color:gray;"><i>Figure 2. Simplified setup flow of a SSH connection.</i></span>
</p>

# Cryptographic Principles and Security Mechanisms
The SSH protocol achieves encryption and authentication through a process called [public key cryptography](https://www.cloudflare.com/learning/ssl/how-does-public-key-encryption-work/). This is a way to encrypt data with two different keys–a public and private key. The public key is available for anyone's use, and the private key is secretly kept by its owner. Possession of both the private key and the public key that correspond to each other are necessary to establish the key owner's identity.

SSH also provides confidentiality by encrypting all transmitted data and integrity through message authentication codes that verify each packet. Beyond security, SSH enhances operational efficiency by enabling remote automation, scripting, and secure backups. It supports agent forwarding and key caching, allowing developers and administrators to authenticate to multiple systems without repeatedly entering credentials.
# Conclusion
SSH remains one of the most reliable security protocols in use today, and it has become a fundamental model for secure remote communication, software deployment, and cloud infrastructure management. Its layered design and cryptographic foundations make it adaptable to evolving security standards and new network technologies. As organizations increasingly rely on remote and automated systems, SSH continues to assist in maintaining confidentiality and trust in digital communications by ensuring secure access, integrity, and accountability.

## References
[The Secure Shell (SSH) Transport Layer Protocol](https://datatracker.ietf.org/doc/html/rfc4253)

[The Secure Shell (SSH) Authentication Protocol](https://datatracker.ietf.org/doc/html/rfc7539)

[The Secure Shell (SSH) Connection Protocol](https://datatracker.ietf.org/doc/html/rfc7539)

[The Secure Shell (SSH) Protocol Assigned Numbers](https://datatracker.ietf.org/doc/html/rfc7539)

[Using DNS to Securely Publish Secure Shell (SSH) Key Fingerprints](https://datatracker.ietf.org/doc/html/rfc7539)

[The Secure Shell (SSH) Protocol Architecture](https://datatracker.ietf.org/doc/html/rfc7539)

[SSH Protocol – Secure Remote Login and File Transfer](https://www.ssh.com/academy/ssh/protocol)

[What is SSH? | Secure Shell (SSH) protocol](https://www.cloudflare.com/learning/access-management/what-is-ssh/)