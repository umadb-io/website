---
head:
  - - meta
    - name: description
      content: How to use the UmaDB CLI
  - - meta
    - name: keywords
      content: UmaDB, binary, download, downloads, install, linux, macOS, Cargo 
---

# Using the CLI

## Options

After [installing](./install) the `umadb` binary, you can run it from the command line.

```
umadb --listen 127.0.0.1:50051 --db-path ./uma.db
```

`umadb` supports the following command-line options:

- `--db-path` — Path to the database file or directory 
    - also via environment variable `UMADB_DB_PATH`
- `--listen` — Server bind address (e.g. `127.0.0.1:50051`)
    - also via environment variable `UMADB_LISTEN`
- `--tls-cert` — Optional file path to TLS server certificate
    - also via environment variable `UMADB_TLS_CERT`
- `--tls-key` — Optional file path to TLS server private key
    - also via environment variable `UMADB_TLS_KEY`
- `--api-key` — Optional API key for authenticating clients
    - also via environment variable `UMADB_API_KEY`
- `--read-method` — Read method (mmap or fileio)
    - also via environment variable `UMADB_READ_METHOD`
- `--page-cache-max-pages` — Page cache max pages (0 to disable)
    - also via environment variable `UMADB_PAGE_CACHE_MAX_PAGES`
- `--page-cache-max-mb` — Page cache max size in MB (0 to disable)
    - also via environment variable `UMADB_PAGE_CACHE_MAX_MB`
- `--zero-fill-pages` — Zero-fill pages (true/false)
    - also via environment variable `UMADB_ZERO_FILL_PAGES`
- `-h, --help` — Print help
- `-V, --version` - Print version

## Example with TLS and API key

The following command starts a UmaDB server with TLS enabled and an API key:

```bash
umadb \
  --db-path ./uma.db  \
  --listen 127.0.0.1:50051 \
  --tls-cert server.pem \
  --tls-key server.key \
  --api-key umadb:example-api-key-4f7c2b1d9e5f4a038c1a \
  --page-cache-max-mb 3000
```

You can generate a `server.key` and `server.pem` pair using `openssl`.

## Self-signed Certificate

For development and testing purposes, you can create a self-signed certificate with the following command:

```bash
openssl req \
  -x509 \
  -newkey ed25519 \
  -keyout server.key \
  -out server.pem \
  -days 365 \
  -nodes \
  -subj "/CN=localhost" \
  -addext "basicConstraints = CA:FALSE" \
  -addext "subjectAltName = DNS:localhost"
```

Explanation:
* `-x509` — creates a self-signed certificate (instead of a CSR).
* `-newkey` ed25519 — generates a new Ed25519 private key for certificate signing and TLS server authentication.
* `-keyout` server.key — output file for the private key.
* `-out` server.pem — output file for the certificate.
* `-days` 365 — validity period (1 year).
* `-nodes` — don’t encrypt the private key with a passphrase.
* `-subj` "/CN=localhost" — sets the certificate’s Common Name (CN).
* `-addext` "basicConstraints = CA:FALSE" — marks the cert as not a Certificate Authority.
* `-addext` "subjectAltName = DNS:localhost" — adds a SAN entry, required by modern TLS clients.

## Post-Quantum TLS

UmaDB supports hybrid post-quantum key exchange using **X25519MLKEM768** over TLS 1.3.

X25519MLKEM768 combines two key-exchange algorithms:

- **X25519:** Elliptic-curve Diffie-Hellman key exchange.
- **ML-KEM-768:** NIST-standardized post-quantum key encapsulation mechanism (FIPS 203).

Both algorithms contribute to the negotiated shared secret, providing protection against classical and quantum-capable attacks on key exchange.

Post-quantum key exchange is negotiated during the TLS handshake and does not require a special certificate. Existing TLS certificates and private keys can be used for server authentication.

### Verifying Post-Quantum Key Exchange

You can verify that UmaDB negotiates hybrid post-quantum key exchange using OpenSSL 3.5 or later.

First, verify your OpenSSL version:

```bash
openssl version
```

Then connect to your UmaDB server, explicitly requesting the hybrid key-exchange group:

```bash
openssl s_client \
  -connect localhost:50051 \
  -servername localhost \
  -tls1_3 \
  -groups X25519MLKEM768 \
  -CAfile server.pem \
  -verify_return_error \
  -brief
```

Replace `localhost:50051` with your UmaDB server address and `server.pem` with the certificate (or trusted CA certificate) used to verify the server.

A successful connection should report:

```text
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Negotiated TLS1.3 group: X25519MLKEM768
Verification: OK
```

The negotiated group confirms that the connection uses hybrid post-quantum key exchange rather than a classical-only key exchange.

**Note:** Both the server and client TLS implementations must support X25519MLKEM768. Requesting the group from the client does not guarantee its use; the negotiated group must be verified. If the server does not support it, the handshake will fail when this is the only permitted group.

This hybrid approach also helps mitigate *harvest-now, decrypt-later* attacks, where encrypted traffic is collected today in anticipation of future advances in quantum computing.
