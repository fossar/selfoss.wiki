Here is an example of `Caddyfile` for running selfoss. Not sure this is the most idiomatic config, the main thing is making sure `/data/logs`, `/data/sqlite` and `/config.ini` are not accessible.

You might need to adjust:
- domain to run selfoss on: `example.com`
- path selfoss is installed to: `/var/www/selfoss`
- [php-fpm socket path](https://caddyserver.com/docs/caddyfile/directives/php_fastcgi#examples): `/var/run/php-fpm/php-fpm.sock`

```caddy
example.com {
    root * /var/www/selfoss

    @media path /favicons/* /thumbnails/*
    handle @media {
        rewrite * /data{path}
        file_server
    }

    @assets {
        file /public{path}
    }
    handle @assets {
        rewrite * /public{path}
        file_server
    }

    @user_assets path /user.js /user.css
    handle @user_assets {
        file_server
    }

    handle {
        try_files /index.php
        php_fastcgi unix//var/run/php-fpm/php-fpm.sock
    }
}
```