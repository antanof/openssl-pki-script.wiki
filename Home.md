# OpenSSL
## Private Key
### Create DSA private key
```bash
openssl dsaparam -out dsakey.pem -genkey 1024
```
### Create ECDSA private key
```bash
openssl ecparam -genkey -out eckey.pem -name prime256v1
```
### Create ECDH private key
Private Keys
```bash
openssl ecparam -out ecparam.pem -name prime256v1
openssl genpkey -paramfile ecparam.pem -out ecdhkey.pem
```
Encrypt with passphrase
```bash
openssl ec -in ecdhkey.pem -out ecdhkey_encrypted.pem -aes256
```
You can pipe the two latest commands for more security:
```bash
openssl genpkey -paramfile ecparam.pem | openssl ec -out ecdhkey_encrypted.pem -aes256
```
Extract the public ECDH key
```bash
openssl ec -in ecdhkey_encrypted.pem -pubout -out public.pem
```
### Create DH private key
```bash
openssl dhparam -out dhparam.pem 2048
openssl genpkey -paramfile dhparam.pem -out dhkey.pem
```
## Certificate
### Create csr
```bash
openssl req -new -sha256 -key ecdhkey_encrypted.pem -out csr.csr
```
### Request x509
```bash
openssl req -x509 -sha256 -days 365 -key ecdhkey_encrypted.pem -in csr.csr -out certificate.pem
```
### Generate .pfx or .p12
```bash
openssl pkcs12 -export -out certificate.p12 -in certificate.pem -inkey ecdhkey_encrypted.pem -passin "pass:your_password" -passout "pass:your_password"
```
### Convert .pem to .cert
```bash
openssl x509 -outform der -in your-cert.pem -out your-cert.crt

```
## Import to Azure Key Vault
```bash
az keyvault certificate import --vault-name keyv4ult --name test-ecdh --password "your_password" --file certificate.pfx
```
## Generate Password
```bash
openssl rand -base64 14
```
# Certificates Jungle
File extensions can be (very) loosely seen as a type system.
## PEM
    .pem stands for PEM, Privacy Enhanced Mail; it simply indicates a base64 encoding with header and footer lines. Mail traditionally only handles text, not binary which most cryptographic data is, so some kind of encoding is required to make the contents part of a mail message itself (rather than an encoded attachment). The contents of the PEM are detailed in the header and footer line - .pem itself doesn't specify a data type - just like .xml and .html do not specify the contents of a file, they just specify a specific encoding;
## Key
    .key can be any kind of key, but usually it is the private key - OpenSSL can wrap private keys for all algorithms (RSA, DSA, EC) in a generic and standard PKCS#8 structure, but it also supports a separate 'legacy' structure for each algorithm, and both are still widely used even though the documentation has marked PKCS#8 as superior for almost 20 years; both can be stored as DER (binary) or PEM encoded, and both PEM and PKCS#8 DER can protect the key with password-based encryption or be left unencrypted;
## CSR
    .csr or .req or sometimes .p10 stands for Certificate Signing Request as defined in PKCS#10; it contains information such as the public key and common name required by a Certificate Authority to create and sign a certificate for the requester, the encoding could be PEM or DER (which is a binary encoding of an ASN.1 specified structure);
## CRT
    .crt or .cer stands simply for certificate, usually an X509v3 certificate, again the encoding could be PEM or DER; a certificate contains the public key, but it contains much more information (most importantly the signature by the Certificate Authority over the data and public key, of course).

There are quite a few other extensions that you will find as well:
## P8
    .p8, .pkcs8 are private keys. PKCS#8 defines a way to encrypt private keys using e.g. a password. However, quite often, only the inner unencrypted PKCS#8 structure is used instead (which just defines the type of key). The inner structure can then e.g. contain a PKCS#1 formatted private key for RSA or a SEC1 one for Elliptic Curves.

    [X9.62 defined commonly-used formats for EC public key and parameters (curve), but I'm pretty sure not private key although I won't spend my money to verify; for publickey and parameters SEC1 cites X9.62, and rfc5480 cites both SEC1 and X9.62, but for privatekey rfc5915 cites only SEC1 which cites nothing. Also I would say: generally not transported, but still fairly commonly PEM encoded, because many programs that use a separate key file or section, often via the OpenSSL library, require or prefer PEM: Apache httpd, nginx, haproxy, nodejs, python, wget and some curl; also Apache tomcat depending on version and option. But Java natively uses PKCS#8 DER, unencrypted.]
## P12 / PFX
    .p12 or .pfx is a PKCS#12 defined key store, commonly password protected. It can contain trusted certificates, private key(s) and their certificate chain(s), but also other information such as secret keys and (very uncommonly) other personal information; .p12 is usually binary / DER encoded. PKCS#12 has lots of options plus extensions (i.e. attribute OIDs) with varying support, so it is not safe to assume that every P12 file will work in anything that uses (some) P12 files.
## CRL
    .crl is a Certificate Revocation List which is defined within the X.509v3 certificate specifications, and this is usually DER encoded as well.
## P7B
    .p7b or .p7c is a specialized kind of PKCS#7/CMS message: a SignedData that doesn't contain data and isn't signed, and is used only to as a way to conveniently handle a group of certificates and/or CRLs. In particular it is often used as a way to handle the certificates which make up a 'chain' or 'bundle' as a single, well-defined unit. Other kinds of PKCS#7/CMS messages exist but are less used, and may have extensions like .p7 or .p7m, except that detached signatures, as a special case, are usually .p7s. In addition S/MIME is layered on top of CMS: S/MIME messages are really CMS messages wrapped in MIME format, and as such are usually identified by the MIME-type (aka media-type) in the message not by a file extension.
