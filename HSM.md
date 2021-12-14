# Nitrokey HSM 2

Install opensc on your system and verify:
```bash
opensc-tool --list-readers
```

Initialize DKEK:
```bash
sc-hsm-tool --create-dkek-share dkek-share-1.pbe
```

NOTE: With sc-hsm-embedded
You can compile in order to avoid libsc-hsm-pkcs11.so
See [sc-hsm-embedded repo](https://github.com/CardContact/sc-hsm-embedded/tree/master)


When initialize the hsm with KEK:
```bash
sc-hsm-tool --initialize --so-pin 3537363231383830 --pin 648219 --dkek-shares 1
```
You can have more than 1 dkek share (for ex. --dkek-shares 2 => dkek-share-1.pbe, dkek-share-2.pbe)
The card is not initialized yet if you enabled DKEK shares. You can check how many DKEK shares need to be imported using the below command:
```bash
sc-hsm-tool
```

Import your KEK in the HSM:
```bash
sc-hsm-tool --import-dkek-share dkek-share-1.pbe
```
Print your KEK:
```bash
openssl base64 -in dkek-share-1.pbe
```

### PIN & SO-PIN
```bash
pkcs11-tool --login --pin 648219 --change-pin --new-pin 123456
```
```bash
pkcs11-tool --module /usr/local/lib/opensc-pkcs11.so --login --login-type so --so-pin 3537363231383830 --change-pin --new-pin 0123456789012345
```

### DUMP
```bash
pkcs15-tool --dump
```

### HSM2 Model :
* Cryptographic algorithms:
> RSA, ECC, AES
* Key lengths:
> RSA 1024-4096 bit, ECC 192-521 bit,AES 128-256 bit
* Padding/Variants:
> RSAES-OAEP, RSAES-PKCS1-v1_5,RSASSA-PSS, RSASSA-PKCS1-v1_5, ECDH, ECDH withHMAC KDF, ECDSA
* Elliptic curves:
> SECG / NIST P-192, P-256, P-384, P-521(secp192r1/prime192v1, secp256r1/prime256v1, secp384r1/prime384v1, secp521r1/prime521v1);

> Bitcoin Koblitz curve: secp192k1, secp256k1, secp384k1, secp521k1;

> RFC 5639: brainpoolP192r1, brainpoolP224r1, brainpoolP256r1, brainpoolP320r1, brainpoolP384r1, brainpoolP512r1
* Hash algorithms:
> SHA-1, SHA-256, SHA-384, SHA-512, internal and external hashing supported

### CREATE A KEY:
```bash
pkcs11-tool --module opensc-pkcs11.so -l --keypairgen --key-type EC:prime256v1 --id 20 --label "HSM EC User Key"
```
```bash
pkcs11-tool --module opensc-pkcs11.so --login --pin '<your_pin>' --keypairgen --key-type rsa:4096 --id 30 --label "HSM SSH Key"
```
Read last key:
```bash
pkcs15-tool --read-ssh-key 30
```
Using SSH:
```bash
ssh -o "PKCS11Provider opensc-pkcs11.so" user@X.X.X.X
or
ssh -I opensc-pkcs11.so user@X.X.X.X
```
Create a key with libsc-hsm-pkcs11.so (sc-hsm-embedded)
```bash
pkcs11-tool --module /usr/local/lib/libsc-hsm-pkcs11.so --login --pin $PIN --keygen --key-type AES:32 --id 50 --label "AES Matt Key" --mechanism AES-KEY-GEN
Using slot 0 with a present token (0x1)
Key generated:
Secret Key Object; AES length 32
  label:      AES Matt Key
  ID:         50
  Usage:      encrypt, decrypt
  Access:     sensitive, always sensitive, never extractable, local
```


Remove object:
```bash
pkcs11-tool --module opensc-pkcs11.so --login --pin '<your_pin>' --delete-object --type cert --id 30
pkcs11-tool --module opensc-pkcs11.so --login --pin '<your_pin>' --delete-object --type privkey --id 30
pkcs11-tool --module opensc-pkcs11.so --login --pin '<your_pin>' --delete-object --type data --label "HSM SSH Key"
pkcs11-tool --module libsc-hsm-pkcs11.so --login --pin '<your_pin>' --delete-object --type secrkey --id 50
```

### PKI
list tokens
```bash
p11tool --list-tokens
```

list objects in token
```bash
p11tool --login --list-all "pkcs11:model=PKCS%2315%20emulated;manufacturer=www.CardContact.de;serial=DENK6548798;token=SmartCard-HSM%20%28UserPIN%29"
```
Create a root CA with a private key (URI reference)
```bash
openssl req -new -x509 -days 7300 -sha256 -extensions v3_ca -engine pkcs11 -keyform engine -key " pkcs11:model=PKCS%2315%20emulated;manufacturer=www.CardContact.de;serial=DENK0103274;token=SmartCard-HSM%20%28UserPIN%29;id=%14;object=Private%20Key;type=private " -out /root/ca/root.crt
```
Generate an intermediate CA
```bash
openssl ca -config /root/ca/openssl.cnf -extensions v3_intermediate_ca -days 3650 -notext -md sha256 -engine pkcs11 -keyform engine -keyfile "pkcs11:model=PKCS%2315%20emulated;manufacturer=www.CardContact.de;serial=DENK0101954;token=SmartCard-HSM%20%28UserPIN%29;id=%12;object=Private%20Key;type=private" -in intermediate.csr.pem -out intermediate.cert.pem
```
and finaly a Client Certificates from the intermediate certificate authority
```bash
openssl req -new -newkey rsa:2048 -nodes -keyout server.key -out server.csr
openssl ca -config /root/ca/intermediate/openssl.cnf -extensions server_cert -days 375 -notext -md sha256 -in server.csr -out clientcert.pem
```

### ENCRYPTION

```bash
pkcs15-tool --read-public-key 30 > publickey.pem
openssl rsautl -inkey publickey.pem -pubin -encrypt -pkcs -in smallfile -out smallfile.pkcs1
```

decrypt:
```bash
pkcs15-crypt --decipher --key 30 --input smallfile.pkcs1 --pkcs1 --raw > smallfile
```
### SECRETS

You can write secrets in your HSM:

```bash
pkcs11-tool --module opensc-pkcs11.so --login --pin '<your_pin>' --write-object ~/tmp/file_with_your_secret --type data --id 5 --label 'my-pass' --private
```
to read the secret:
```bash
pkcs11-tool --module opensc-pkcs11.so --login --pin '<your_pin>' --read-object --type data --label 'my-pass'
```
to list the secrets:
```bash
pkcs11-tool --list-objects --type data --login
```
delete your secret:
```bash
pkcs11-tool --module opensc-pkcs11.so --login --pin '<your_pin>' --delete-object --type data --application-label my-pass
```