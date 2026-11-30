# Web Server and HTTPS

This page publishes KeyAnyWhere on your domain with Apache: a site that serves only the `webroot/` folder, and a free HTTPS certificate from Let's Encrypt. HTTPS is not optional: with `debug` off, KeyAnyWhere refuses plain HTTP, and its session cookie only travels over HTTPS.

## Before you start

- The steps up to the [Insecure Password Catalog](Insecure-Password-Catalog) are done.
- Your domain already points to this server (DNS), and ports 80 and 443 are open: Let's Encrypt checks the domain over port 80.

Set your domain once for the blocks below:

```bash
KAW_DOMAIN=kaw.example.com
```

## 1. Create the site

Only `webroot/` is public: the rest of the project (configuration, code, logs) stays out of reach of the browser. `AllowOverride All` lets the `webroot/.htaccess` file route every URL to KeyAnyWhere.

```bash
sudo tee /etc/apache2/sites-available/keyanywhere.conf > /dev/null <<EOF
<VirtualHost *:80>
    ServerName $KAW_DOMAIN
    DocumentRoot /var/www/keyanywhere/webroot

    <Directory /var/www/keyanywhere/webroot>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog \${APACHE_LOG_DIR}/keyanywhere-error.log
    CustomLog \${APACHE_LOG_DIR}/keyanywhere-access.log combined
</VirtualHost>
EOF
```

Turn on the new site and turn off the Debian placeholder page:

```bash
sudo a2ensite keyanywhere && sudo a2dissite 000-default
```

```bash
sudo apache2ctl configtest
```

The last command should print `Syntax OK`.

```bash
sudo systemctl reload apache2
```

## 2. Get the HTTPS certificate

Certbot asks Let's Encrypt for a certificate, creates the HTTPS version of the site, redirects HTTP to HTTPS, and renews the certificate on its own before it expires.

```bash
sudo apt install -y certbot python3-certbot-apache
```

```bash
sudo certbot --apache --redirect -d "$KAW_DOMAIN"
```

Certbot asks for an e-mail (for expiry warnings) and for your agreement with the terms. Check that automatic renewal works:

```bash
sudo certbot renew --dry-run
```

> [!TIP]
> More detail on Apache and certificates is in the posts [Instalando o Apache2 e configurando SSL/TLS](https://avds.eti.br/programacao/instalando-o-apache2-e-configurando-ssl-tls/399/) (in Portuguese).

## 3. Check that it worked

The HTTP address must redirect to HTTPS, and the HTTPS address must answer through KeyAnyWhere. As no user exists yet, the login page sends you to the first-run setup.

```bash
curl -sI "http://$KAW_DOMAIN/" | head -n 1
```

```bash
curl -s -o /dev/null -D - "https://$KAW_DOMAIN/users/login" | grep -iE '^(HTTP|location|strict-transport-security)'
```

The first answer is `HTTP/1.1 301 Moved Permanently`. The second is:

```text
HTTP/1.1 302 Found
Location: https://kaw.example.com/users/config-inicial
strict-transport-security: max-age=31536000; includeSubDomains; preload
```

## Next step

[First-Run Setup](First-Run-Setup)
