## [wolfSSL Embedded SSL/TLS Library](https://wolfssl.com/wolfSSL/Products-wolfssl.html)

### What is it?
The wolfSSL embedded TLS library is a lightweight [SSL/TLS library](https://www.wolfssl.com/wolfSSL/ssl-library.html) written in ANSI standard C and targeted for embedded and RTOS environments - primarily because of its small size, speed, and feature set.  It is commonly used in standard operating environments as well because of its royalty-free pricing and cross-platform support.  wolfSSL supports industry standards up to the current TLS 1.2 level, is up to 20 times smaller than OpenSSL, and offers progressive ciphers such as ChaCha20, Curve25519, NTRU, and Blake2b.  User benchmarking and feedback reports dramatically better performance when using wolfSSL over OpenSSL. wolfSSL is a more tested and secure alternative to OpenSSL. For more on testing at wolfSSL please see our [testing blog post](https://wolfssl.com/wolfSSL/Blog/Entries/2016/2/12_Overview_of_Testing_in_wolfSSL.html).

### Ease of Use
wolfSSL is built for maximum portability and is generally very easy to compile on new platforms.  Several abstraction layers (including operating system, Custom I/O, and Standard C library), a simple API, and an OpenSSL compatibility layer make it easier than ever to get working in your environment or on your platform. For porting to non-standard environments wolfSSL has put together a [porting guide](https://wolfssl.com/wolfSSL/Docs-wolfssl-porting-guide.html) for our users!

### Language Support
wolfSSL supports the C programming language as a primary interface. It also supports several other host languages, including Java, C#, PHP, Perl, and Python (through a swig interface). Supported languages documentation can be found on our [documents page](https://wolfssl.com/wolfSSL/Docs.html) under the "Technical Documentation" section. If you have an interest in using wolfSSL in another programming language that it does not currently support, please contact wolfSSL. 

For Java users, the [wolfSSL JNI](https://www.wolfssl.com/wolfSSL/Products-wolfssljni.html) package has been designed to be used specifically with wolfSSL. This provides a JNI wrapper around wolfSSL to save Java developers time and effort.

### Features
* SSL 3.0, TLS 1.0, 1.1 and 1.2 support (client and server)
* DTLS 1.0 and 1.2 support (client and server)
* Minimum size of 20-100 kB, depending on build options and operating environment
* Runtime memory usage between 1-36 kB (depending on I/O buffer sizes, public key algorithm, and key size)
* OpenSSL compatibility layer
* OCSP and CRL support
* Multiple Hashing Functions
    - MD2, MD4, MD5, SHA-1, SHA-2, SHA-256, SHA-384, SHA-512, BLAKE2b, RIPEMD-160, Poly1305
* Block and Stream Ciphers
    - AES (CBC, CTR, GCM, CCM), Camellia, DES, 3DES, ARC4, RABBIT, HC-128, ChaCha20, IDEA
* Public Key Options
    - RSA, DSS DH, EDH, NTRU
* Password-based Key Derivation
    - HMAC, PBKDF2, PKCS#5
* ECC Support
    - ECDH-ECDSA, ECDHE-ECDSA, ECDH-RSA, ECDHE-RSA
* RSA Key Generation
* Client authentication support
* PSK Pre-Shared Keys
* Simple API
* Persistent session and certificate cache
* zlib compression support
* Interchangeable crypto and certificate libraries
* PEM and DER certificate support
* X.509 v3 RSA and ECC Signed Certificate Generation
* PKCS #7 - Cryptographic Message Syntax (CMS)
* PKCS #10 - Certificate Signing Request (CSR)
* PKCS #8, #5, #12 Private Key Encryption
* Supported TLS Extensions
    - SNI (Server Name Indication)
    - Maximum Fragment Length
    - Truncated HMAC
    - Supported Elliptic Curves
    - ALPN
* Certificate Manager
* QSH (Quantum-Safe Handshake) Extension
* SRP (Secure Remote Password)
* Hardware Cryptography Support
    - Intel AES-NI support, AVX1/2
    - STM32F2/F4 hardware crypto support
    - Cavium NITROX support
    - Freescale CAU / mmCAU / SEC support
    - Microchip PIC32MZ hardware crypto support
* SSL Sniffer (SSL Inspection)
* IPv4 and IPv6 support
* Abstraction Layers / User Callbacks
    - C Standard Library, Custom I/O, Memory hooks, Logging callbacks, User Atomic Record Layer Processing, Public Key
* MySQL integration
* Lighttpd, GoAhead, Mongoose web server support
* stunnel support
* OpenSSH support


### Federal Information Processing Standards (FIPS) certified
wolfSSL offers a FIPS solution. Please visit our [FIPS FAQ](https://www.wolfssl.com/wolfSSL/fips.html) for more information

### Supported Operating Systems
Win32/64, Linux, Mac OS X, Solaris, ThreadX, VxWorks, FreeBSD, NetBSD, OpenBSD, embedded Linux, Haiku, OpenWRT, iPhone (iOS), Android, Nintendo Wii and Gamecube through DevKitPro, QNX, MontaVista, OpenCL, NonStop, TRON/ITRON/µITRON, Micrium's µC/OS, FreeRTOS/OpenRTOS, Freescale MQX, Nucleus, TinyOS, HP/UX, ARC MQX, TI-RTOS, uTasker

### Resources
wolfSSL Website: [[https://www.wolfssl.com]] <br/>
wolfSSL Manual: [[https://wolfssl.com/wolfSSL/Docs-wolfssl-manual-toc.html]] <br/>
wolfSSL API Reference: [[https://wolfssl.com/wolfSSL/Docs-wolfssl-manual-17-wolfssl-api-reference.html]]<br/>
wolfCrypt API Reference: [[https://wolfssl.com/wolfSSL/Docs-wolfssl-manual-18-wolfcrypt-api-reference.html]]