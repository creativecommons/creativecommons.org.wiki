# Making a snakeoil key

For local test machines only, do not use for production machines.

    sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/creativecommons.devel.key -out /etc/ssl/private/creativecommons.devel.crt
