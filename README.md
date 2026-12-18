# Message Crypto

An end-to-end encrypted chat in Node.js: clients talk to each other through a broker over TLS, and every message is encrypted with the recipient's RSA public key so the broker cannot read it.

## 📚 About

CS4203 (Security and Privacy), practical P2, University of St Andrews, 2022. Solo project.

## 🎯 What it does

* Clients log in with a username and get a message template: `@<username> message` to send, `/refresh` to fetch public keys, `/exit` to quit.
* The server announces when users connect and disconnect and reports when a recipient is not online.
* The report covers login, messaging an unknown user, messaging without having the recipient's key, a valid exchange, and disconnects.

## 🧠 How it works

* **TLS**: client and server use Node's `tls` module on port 8000. The client trusts the server certificate in `cert/`, which protects the client-to-server link against man-in-the-middle attacks.
* **Per-client RSA keys**: each client generates a 2048-bit RSA key pair at start-up (`generateKeyPairSync`) and sends the public key at login. Messages are encrypted with `publicEncrypt` (OAEP, SHA-256) and decrypted with `privateDecrypt`.
* **Broker**: the server keeps a list of users (username, public key, socket) and only relays encrypted data. It never holds a private key.
* **Messages**: JSON objects with a `type` of `login`, `message` or `keyinfo`.
* **Not done** (per the report): non-repudiation (signing), stored user passwords, a message queue, and pushing all public keys to new users instead of using `/refresh`.

## 🔑 Create certificates

The `cert/` folder already holds a certificate and private key. The key is a local demo one for this coursework, committed on purpose; do not reuse it anywhere real. The committed certificate was valid for 365 days from November 2022, so it has expired and clients now fail with `CERT_HAS_EXPIRED`. Regenerate it with:

``` sh
openssl genrsa -out server-key.pem 4096
openssl req -new -key server-key.pem -out server.csr -passout pass:3 -subj "/C=FR/ST=./L=./O=ACME Signing Authority Inc/CN=localhost"
openssl x509 -req -days 365 -passin pass:3 -in server.csr -key server-key.pem -set_serial 01 -out server-cert.pem 
```

(Run these in `cert/`.)

## ▶️ Run server and client

``` sh
npm run server
npm run client
```

Start the server first, then one client per terminal. Note: in this repository the sources are committed as `server.txt`, `client.txt` and `utils/crypto.txt`, but `package.json` and the imports expect `server.js`, `client.js` and `utils/crypto.js`. Rename them before running. With those renames the server starts, and a client connects until it hits the expired certificate above; I did not test a full chat with a regenerated certificate.

## 📄 Report

[report/CS4203-P2.pdf](./report/CS4203-P2.pdf) (sources: `report/Report.org`, `report/Report.tex`).
