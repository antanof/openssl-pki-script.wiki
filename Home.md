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
