# Prerequisites
- A web server (Apache 2.4 preferred)
    * If using Apache, mod_rewrite should be enabled.
    * If using a web server other than apache, you will need to convert the configuration in .htaccess to configuration that your web server understands.
- MySQL >= 5.6.0 or MariaDB >= 10.1.0 database
- PHP 7.2 with dom, json, session, curl, date and pdo_mysql extensions enabled
- apt-transport-https

# Installing
Phroses can be installed on a Debian machine using the below commands:

```
wget -qO - https://deb.cythral.com/key | apt-key add -
echo "deb https://deb.cythral.com stretch main" >> /etc/apt/sources.list
apt-get update && apt-get install phroses
```

