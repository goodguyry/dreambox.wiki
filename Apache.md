# Apache Info

A site's files will always be in `/home/<user>/<root>/`

## File structure

Files are located at `/usr/local/dh/apache2/apache2-dreambox/`

```txt
/usr/local/dh/apache2/apache2-dreambox/
└── etc
    ├── httpd.conf
    ├── vhosts
    │   └── <domain-name>.conf
    └── ssl.crt
        ├── ca-chain.cert.pem
        ├── dreambox.crt
        └── dreambox.key
```

Each site gets it's own `.conf` file in `/usr/local/dh/apache2/apache2-dreambox/vhosts/`

## Restart Apache:

```shell
sudo /etc/init.d/httpd2 restart
```

## Logs

`error.log` and `access.log` are at `/var/log/apache2/dreambox/<host>/`
