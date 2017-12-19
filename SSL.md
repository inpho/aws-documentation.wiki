https://inphoproject.org uses a Let's Encrypt! domain verification (DV) certificate.

# Downloading certbot
```
cd /var/inpho/bin

wget https://dl.eff.org/certbot-auto
chmod a+x certbot-auto
```

# Verifying certbot
Follow [these instructions](https://certbot.eff.org/docs/install.html#certbot-auto) to verify keys.

# Running `certbot-auto` on Amazon Linux
```
certbot-auto certonly --standalone -d example.com --debug
```

The e-mail is the AWS e-mail.

# Installation of keys
`/etc/letsencrypt/live/inphoproject.org/fullchain.pem`
`/etc/letsencrypt/live/inphoproject.org/privkey.pem`

Decent starting point: https://coderwall.com/p/e7gzbq/https-with-certbot-for-nginx-on-amazon-linux

# Configure auto-renewal
