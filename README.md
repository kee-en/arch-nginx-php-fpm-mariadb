# Arch Linux LEMP setup

This guide installs Nginx, MariaDB, PHP-FPM, and the PHP modules needed for local development on Arch Linux.

## 1. Update the system

```sh
sudo pacman -Syu
```

## 2. Install Nginx, MariaDB, and PHP

```sh
sudo pacman -S nginx mariadb php php-fpm
```

## 3. Initialize MariaDB

Initialize the MariaDB data directory once:

```sh
sudo mariadb-install-db --user=mysql --basedir=/usr --datadir=/var/lib/mysql
```

Start and enable MariaDB:

```sh
sudo systemctl enable --now mariadb
sudo systemctl status mariadb
```

Run the security setup:

```sh
sudo mariadb-secure-installation
```

## 4. Configure PHP

Edit `/etc/php/php.ini`:

```sh
sudo nano /etc/php/php.ini
```

Enable the extensions required by your application. For MariaDB/MySQL applications, commonly enable:

```ini
extension=mysqli
extension=pdo_mysql
```

Find available PHP packages and extensions with:

```sh
pacman -Ss '^php'
```

Start and enable PHP-FPM:

```sh
sudo systemctl enable --now php-fpm
sudo systemctl status php-fpm
```

Verify that the PHP-FPM socket exists:

```sh
ls -l /run/php-fpm/php-fpm.sock
```

## 5. Configure Nginx

Back up the default configuration:

```sh
sudo cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
```

Edit `/etc/nginx/nginx.conf`:

```sh
sudo nano /etc/nginx/nginx.conf
```

Use the following minimal configuration. Replace `/srv/http` with your document root.

```nginx
user http;
worker_processes auto;

error_log logs/error.log;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include mime.types;
    default_type application/octet-stream;

    sendfile on;
    keepalive_timeout 65;

    server {
        listen 80;
        server_name localhost;
        root /srv/http;

        index index.php index.html index.htm;
        charset utf-8;
        autoindex on;

        location / {
            try_files $uri $uri/ =404;
        }

        location ~ \.php$ {
            try_files $uri =404;
            fastcgi_pass unix:/run/php-fpm/php-fpm.sock;
            fastcgi_index index.php;
            include fastcgi.conf;
        }

        location ~ /\.ht {
            deny all;
        }
    }
}
```

For a CodeIgniter application in `/srv/http/ci-folder`, add this block inside the `server` block:

```nginx
location /ci-folder/ {
    try_files $uri /ci-folder/index.php$is_args$args;
}
```

Test and start Nginx:

```sh
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

## 6. Restart the services

After changing PHP or Nginx configuration:

```sh
sudo systemctl restart php-fpm
sudo systemctl restart nginx
```
