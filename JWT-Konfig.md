Navigiere in den Ordner **vinovibes/vino-api/src/main/resources**.

Generiere dort den privaten Schlüssel:

```bash
openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048
```

Extrahiere den öffentlichen Schlüssel aus dem privaten Schlüssel:

```bash
openssl rsa -pubout -in private_key.pem -out public_key.pem
```