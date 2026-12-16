# certbotによる証明書の作成

```sh
certbot certonly --non-interactive --agree-tos --webroot -w /var/www/html -d hoge.example.com --email hoge@example.com
```

# certbotによるRSA 4096bitの明示

## 新規取得・再発行の場合

```sh
certbot certonly --webroot -w /var/www/html -d example.com --key-type rsa --rsa-key-size 4096 --force-renewal
```

## 次回更新時から適用

```sh
sudo vi /etc/letsencrypt/renewal/example.com.conf
```

**/etc/letsencrypt/renewal/example.com.conf**
```ini
[renewalparams]
account = xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
authenticator = webroot
key_type = rsa
rsa_key_size = 4096
```

## サーバー全体（今後作るすべての証明書）のデフォルトにする

```sh
sudo vi /etc/letsencrypt/cli.ini
```

**/etc/letsencrypt/cli.ini**
```ini
key-type = rsa
rsa-key-size = 4096
```
