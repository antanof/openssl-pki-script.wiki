# Nitrokey

Install opensc on your system and verify:
```bash
opensc-tool --list-readers
```

Initialize KEK:
```bash
sc-hsm-tool --create-dkek-share dkek-share-1.pbe
```

When initialize the hsm with KEK:
```bash
sc-hsm-tool --initialize --so-pin 3537363231383830 --pin '<your_pin>' --dkek-shares 1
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