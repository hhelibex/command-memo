# opensslによる自己署名証明書の作成

## RSA鍵

```sh
openssl req -x509 -newkey rsa:4096 -noenc -keyout example.com.key -subj "/CN=example.com/O=Example Inc." -addext "subjectAltName = DNS:example.com, DNS:localhost" -days 365 -out example.com.crt
```

## ECDSA鍵

### P-256：標準化団体の違いにより指定方法が2種類ある

```sh
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -noenc -keyout example.com.key -subj "/CN=example.com/O=Example Inc." -addext "subjectAltName = DNS:example.com, DNS:localhost" -days 365 -out example.com.crt
```
```sh
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:secp256r1 -noenc -keyout example.com.key -subj "/CN=example.com/O=Example Inc." -addext "subjectAltName = DNS:example.com, DNS:localhost" -days 365 -out example.com.crt
```

### P-384

```sh
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:secp384r1 -noenc -keyout example.com.key -subj "/CN=example.com/O=Example Inc." -addext "subjectAltName = DNS:example.com, DNS:localhost" -days 365 -out example.com.crt
```

# opensslによる証明書の確認

```sh
openssl x509 -in example.com.crt -text -noout
```

# opensslによる秘密鍵の確認

```sh
openssl pkey -in private.key -text -noout
```
