# Terminology

## A. Protocols and layers

### HTTP

The application protocol used to request and deliver **web content** (headers, body, `GET /index.html`).
It has no security of its own.
Everything it sends is plain text.

### TCP

The transport protocol that gives HTTP a **reliable, ordered byte stream** between two `IP:port` endpoints.
It only moves bytes.
It does not hide them or check who is on the other side.

### TLS

Transport Layer Security is a protocol that sits between TCP and HTTP and turns a raw TCP stream into a confidential, tamper-proof, authenticated channel.
Despite the name, it is not a transport protocol in the TCP/IP sense.
In the OSI model it maps most closely to the **session/presentation** layers.
In the practical TCP/IP model it is treated as part of the application layer, because it runs on top of TCP inside the application (a browser, a library like OpenSSL).
The current version is TLS 1.3 (RFC 8446).
TLS 1.2 is still common, while SSL and TLS 1.0/1.1 are obsolete and should be disabled.

### HTTPS

Simply HTTP carried inside a TLS channel, usually on TCP port 443.
HTTP itself does not change at all.
TLS wraps it.

```
+------------------+
|      HTTP        |   What you want to say
+------------------+
|      TLS         |   Makes it secret, untampered, and from the right server
+------------------+
|      TCP         |   Delivers bytes reliably
+------------------+
|      IP          |   Routes packets
+------------------+
```

> Note: HTTP/3 replaces TCP with QUIC (over UDP), and TLS 1.3 is built into QUIC.
The cryptographic ideas below are exactly the same.

&nbsp;

## B. Cryptographic building blocks

**TLS is not one algorithm.**
It is a framework that combines several primitives, each solving a different problem.

### Symmetric encryption

Both sides use the same secret key to encrypt and decrypt.
It is **extremely fast**, so it is used for all the actual data.
Problem: both sides need the same key, and you cannot just send it over the network in the clear.

### Asymmetric (public-key) cryptography
Each party has a mathematically linked **key pair**.
It is slow compared to symmetric crypto, so it is used only at the start, to solve the "how do we agree on a key" and "who are you" problems.

### Key pair (public key + private key)

Two numbers (or mathematical objects) generated together.
The **private key** is kept secret on the server and never leaves it.
The **public key** can be given to anyone.
Whatever one key does, only the other key can undo or check.
**Common confusion: a public key is not an ID or a name.
It is just a large mathematical value.
On its own it says nothing about who owns it, which is exactly why certificates and PKI exist.**

### KEM

Key Encapsulation Mechanism is **a method that lets two parties end up with the same shared secret over a public network, without ever sending that secret.**
In TLS, both key exchange types below (ECDHE and ML-KEM) use ephemeral key pairs, generated fresh for one connection and thrown away afterwards.
**The public halves/keys travel in the handshake as key shares**.

- **Diffie-Hellman (ECDHE, e.g. X25519)**: both sides send an ephemeral public key.
Each side combines its own ephemeral private key with the other side's public key, and both arrive at the same secret.

- **KEM (ML-KEM / Kyber)**: only the client sends an ephemeral public key, called the encapsulation key.
The server uses it to create a random secret and wrap it into a ciphertext, which it sends back.
The client unwraps (decapsulates) the ciphertext with its ephemeral private key and recovers the same secret.

- **Hybrid (X25519MLKEM768)**: both mechanisms run side by side and the two secrets are combined, so the result stays safe as long as either one holds.

> **Important: these ephemeral keys are not the server's certificate key.
> They carry no identity, so on their own they prove nothing about who is on the other side.**
> Ephemeral keys also give **forward secrecy**: stealing the server's long-term private key later does not decrypt past recorded sessions.
> Common confusion: modern TLS does not "encrypt the session key with RSA".
> That was the old RSA key transport method, removed in TLS 1.3 because it had no forward secrecy.

### Digital signature

**Proof that a specific piece of data was approved by the holder of a specific private key, and has not been modified since.
Signing: the private key holder computes a signature over a hash of the data.**
Verifying: anyone with the matching public key checks that signature.
If one bit of the data changes, verification fails.
Examples: `RSA` (used as a signature, e.g. `RSA-PSS`), `ECDSA`, `Ed25519`, and the post-quantum `ML-DSA` (`Dilithium`).
Signatures give **authentication** and **integrity**, not secrecy.

### Hash function

A **one-way fingerprint of data** of any size (e.g. `SHA-256`, `SHA-384`).
Used inside signatures, key derivation and integrity checks.

### KDF

Key Derivation Function **turns the shared secret from the key exchange (KEM) into the actual working keys.**
`TLS 1.3` uses `HKDF`, which produces separate keys for each direction and for each phase of the handshake.

### AEAD

Authenticated Encryption with Associated Data **is the symmetric algorithm that protects the payload.**
It encrypts the data and also attaches a tag, so any tampering is detected.
Examples: `AES-128-GCM`, `AES-256-GCM`, `ChaCha20-Poly1305`.

### Cipher suite

The named combination of algorithms both sides agree to use.
**In TLS 1.3, the cipher suite name only covers the AEAD and hash** (e.g. `TLS_AES_128_GCM_SHA256`).
The key exchange group and the signature algorithm are negotiated separately, through extensions.

### How many algorithms does TLS use?

| # | Job | Type | Example | When |
|---|---|---|---|---|
| 1 | Agree on a shared secret | Key exchange / KEM | X25519, ML-KEM, hybrid X25519MLKEM768 | Handshake |
| 2 | Prove server identity | Digital signature | ECDSA, RSA-PSS, Ed25519, ML-DSA | Handshake |
| 3 | Turn secret into keys | KDF + hash | HKDF-SHA256 | Handshake |
| 4 | Protect the actual data | Symmetric AEAD | AES-GCM, ChaCha20-Poly1305 | Whole session |

> **The payload is never sent plain text after the handshake.**
> It is encrypted and integrity-protected by the AEAD, using keys derived from the key exchange.

&nbsp;

## C. Trust: certificates and PKI

### The problem these solve

The key share exchanged in the handshake are anonymous.
**They prove you just shared a secret with whoever sent them, but not who that is.**
An attacker in the middle could replace the key share with its own public key, run one key exchange with you and another with the real server, and read everything.
**The client needs proof that the server's key share really came from `bank.com`.**
TLS gets that proof from a second, long-term key pair, one that is tied to an identity:

- **The certificate binds `bank.com` to a long-term key share, and a CA guarantees for that binding.**
- The server signs the handshake transcript, including both key shares, with the matching long-term private key (the `CertificateVerify` message).
- If that signature verifies with the certificate's public key, the key shares are proven to come from `bank.com`.
- A replaced key share would change the transcript and break the signature.

> **In short: ephemeral keys create the secret, and long-term keys prove who you created it with.**

### Certificate (X.509)

A small **signed document that binds an identity to a public key.**
It contains, among other things:

- the subject (e.g. `bank.com`, listed in the Subject Alternative Name field)
- the server's public key
- a validity period
- the issuer (which CA signed it)
- the issuer's digital signature over all of the above

*You can think of it as a passport: the public key is the photo, the domain name is the name, and the CA's signature is the government stamp.*

### CA

Certificate Authority is **an organisation trusted to check that whoever requests a certificate really controls the domain**, and then to sign that certificate with the CA's own private key.
Public CA examples: `Let's Encrypt`, `DigiCert`, `Sectigo`, `GlobalSign` and `Google Trust Services.`
Private/internal CA examples: `Microsoft AD CS`, `HashiCorp Vault PKI`, `EJBCA` and `step-ca`.

### Root CA and intermediate CA

A root CA's private key is kept offline and is used only to sign intermediate CA certificates.
Intermediates sign the actual server certificates.
This limits damage if an intermediate is compromised.

### Chain of trust

Server certificate, signed by an intermediate, signed by a root.
The client checks each signature up the chain.

```
[ Root CA cert ]          already in your OS/browser trust store
       | signs
[ Intermediate CA cert ]  sent by the server
       | signs
[ bank.com cert ]         sent by the server, contains bank.com's public key
```

### Trust store

**The list of root CA certificates that your operating system or browser ships with and trusts by default.**
This is the anchor of everything.
You trust a root not because you checked it, but because Microsoft, Apple, Google or Mozilla audited it and put it there.

### Revocation (CRL, OCSP)

Ways to **mark a certificate as no longer valid** before its expiry date, e.g. if its private key leaked.

### PKI

Public Key Infrastructure is the **whole system that makes public keys trustworthy**.
It includes:
- CAs
- Certificates
- Trust stores
- Policies
- Revocation services
- Procedures for issuing and validating all of them.

### Is the PKI a "third party" in the connection?

*Yes, in terms of trust, but mostly no in terms of network traffic.*
**The CA did its work earlier, when it signed the server's certificate.**
During the handshake, the client normally does not contact the CA at all.
It already has the root in its trust store, receives the rest of the chain from the server, and verifies everything locally.
The only optional online contact is revocation checking, and even that is often stapled into the handshake by the server.

### Where do you find a server's public key?

**During every TLS handshake, the server sends you its certificate, in which you can find the server's public key.**
You can see it yourself with these read-only commands:

```bash
openssl s_client -connect example.com:443 -servername example.com -showcerts
curl -v https://example.com
```

In a browser: click the padlock, then view the certificate.

&nbsp;

## D. Post-Quantum pieces

### ML-KEM

`Kyber` (FIPS 203) is a post-quantum KEM.
It replaces the **key exchange** part (`ECDHE`), not signatures.
It does not encrypt the data and does not "encrypt the session key" in the old `RSA` sense.
**It produces a shared/common secret, which then feeds the KDF exactly** like `ECDHE` would.
Today, it is deployed mostly in **hybrid** mode, `X25519MLKEM768`, combining classical `X25519` and `ML-KEM-768`, so the connection stays safe as long as either one holds.
Major browsers and CDNs already use this hybrid by default.

### ML-DSA

`Dilithium` (FIPS 204) is a post-quantum digital signature scheme.
**It replaces `RSA`/`ECDSA` in the authentication part: CA signatures on certificates and the server's handshake signature.**
It is not a PKI.
It is one of the algorithms a PKI uses.
Post-quantum certificates are still being rolled out, because the whole chain (roots, intermediates, browsers) must support them, and `ML-DSA` keys and signatures are much larger.

### Why the urgency differs?

Recorded traffic can be decrypted later by a future quantum computer ("harvest now, decrypt later"), **so the key exchange had to be upgraded first.**
A signature only needs to resist forgery at the moment of the handshake, so signatures can migrate a bit later.

### Summary map

| Concept | Answers the question | Where it lives |
|---|---|---|
| TLS | How do we wrap HTTP securely? | Between TCP and HTTP |
| Key exchange / KEM | How do we get a shared secret? | Handshake |
| AEAD | How do we protect the actual data? | Every record after the handshake |
| Public/private key | What math makes signatures work? | Server holds private, cert carries public |
| Digital signature | Did this key holder really approve this data? | Certificates and `CertificateVerify` |
| Certificate | Whose public key is this? | Sent by the server |
| CA | Who guarantees for that binding? | Has signed the cert in advance |
| Trust store | Which authorities do I believe? | Your OS/browser |
| PKI | The whole trust system | Everywhere above |

&nbsp;

# HTTPS Connection Diagram

Scenario: your PC opens `https://bank.com`, using TLS 1.3.

```
--< Client >--                                --< Server of bank.com >--

===== DNS to find the IP for this hostname =====

 [0] bank.com --> 203.0.113.10

===== Establish a TCP connection =====

 [1] TCP SYN                              --> 
                                          <--  SYN-ACK
     ACK                                  -->

 [2] ClientHello                          -->                   
     Sends suites, key share, random,
     SNI, ALPN 
                                          
                                          <--  [3] ServerHello
                                               Sends key share + the chosen suite

===== Both sides independently compute the same shared secret from the two key shares =====
===== Both feed the same shared secret into HKDF to derive handshake traffic keys =====

                                          <--  [4] EncryptedExtensions
                                          <--  Certificate (bank.com + intermediate)
                                          <--  CertificateVerify (signature)
                                          <--  Finished

 [5] Validate cert chain + signature
 [6] Finished                             -->

===== Both derive application keys =====

 [7] HTTP GET /                           -->  AEAD-encrypted record
                                          <--  [8] HTTP 200 + AEAD-encrypted page
```

&nbsp;

# HTTPS connection steps

## 0. Before TLS: name resolution

The client resolves `bank.com` to an IP address with DNS. Note that classic DNS is not protected by TLS, which is why DoH/DoT exist.

Utility: you need an IP to connect to.

&nbsp;

## 1. TCP three-way handshake

SYN, SYN-ACK, ACK to port 443.

Utility: creates the reliable byte stream that TLS will run over.
Nothing is secure yet.

&nbsp;

## 2. ClientHello

The client sends, in the clear:

- a random value (makes every session unique)
- supported TLS versions and cipher suites
- supported key exchange groups, and an actual **key share** already computed for its preferred one (e.g. X25519MLKEM768)
- supported signature algorithms
- **SNI** (Server Name Indication): the hostname, so a server hosting many sites knows which certificate to send
- **ALPN**: which HTTP version it wants (h2, http/1.1)

Utility: proposes everything at once so the handshake fits in a single round trip.

&nbsp;

## 3. ServerHello and key agreement

The server picks the cipher suite and group, and replies with its own key share.
**Now, both sides independently compute the same shared secret from the two key shares.**
Nobody ever sent that secret over the wire.
Both feed the shared secret and the transcript of the messages so far, into HKDF to **derive handshake traffic keys.**

**Utility: from this point on, everything is encrypted, including the certificate. It should be clarified that at this moment the client has already a secret channel, but it does not yet know who is on the other end.**

&nbsp;

## 4. Server authentication: `Certificate`, `CertificateVerify`, `Finished`

**`Certificate`**: The server sends its certificate and the intermediate CA certificate.

Utility: this delivers the server's public key, plus the CA's claim that this key belongs to `bank.com`.

**`CertificateVerify`**: The server signs a hash of the entire handshake transcript with its **private key**.

Utility: proves the server actually holds the private key matching the certificate.
Anyone can copy a public certificate, but only the real server can produce this signature.
Because the signature covers the key shares, it also proves nobody swapped them in the middle.

**`Finished`**: A MAC over the transcript using a handshake key.

Utility: confirms both sides saw the exact same handshake messages.

&nbsp;

## 5. Client validation (the PKI moment)

The client, locally, checks:

1. The chain: the server cert is signed by the intermediate, and the intermediate is signed by a root that is in the client's OS **trust store**.
2. The name: `bank.com` appears in the certificate's SAN field.
3. The dates: the certificate has not expired and is already valid.
4. Revocation: optionally, the certificate has not been revoked (often via a stapled OCSP response).
5. The `CertificateVerify` signature: it verifies with the public key from the certificate.

If any check fails, the browser shows a certificate error and stops.

**Utility: this is what defeats a man-in-the-middle.
An attacker can do a key exchange with you, but cannot present a CA-signed certificate for `bank.com` and also produce a valid signature without `bank.com`'s private key.**

&nbsp;

## 6. Client Finished

The client sends its own Finished MAC.
Both sides now derive the **application traffic keys** from the same secret, again through HKDF.
The handshake is complete.
Optional: in **mutual TLS (mTLS)** the server also asks for a client certificate, and the client does steps 4 and 5 in reverse.
This is common between services and devices, rarely for normal websites.

&nbsp;

## 7. Encrypted HTTP exchange

The browser now sends a normal HTTP request (`GET / HTTP/2`, cookies, headers).
TLS splits it into records and protects each one with the **AEAD** (e.g. `AES-GCM`) using the application keys.
Each record gets a sequence-based nonce, so records cannot be replayed, reordered or altered without detection.
The server decrypts, handles the request, and sends the response back the same way.

Utility: confidentiality and integrity for every byte of HTTP, including the URL path, headers and cookies.
*What still leaks: the server IP, the SNI hostname (unless Encrypted `Client Hello` is used), and traffic sizes and timing.*

&nbsp;

## 8. Resumption and closing

The server can give the client a **session ticket**.
Next time, the client can resume with a pre-shared key and skip the certificate check, saving time.
To end the session, either side sends a `close_notify` alert, then TCP closes.

&nbsp;

## 9. The whole story in five lines

1. TCP gives a reliable pipe.
2. Key exchange (ECDHE or ML-KEM) gives both sides a shared secret without sending it.
3. Certificates and PKI tell the client whose public key it is talking to.
4. A digital signature (ECDSA, RSA-PSS or ML-DSA) proves the server owns that key and that the handshake was not tampered with.
5. Symmetric AEAD encryption, keyed from the shared secret, protects all the HTTP data that follows.
