# Prerequisites
- A web server (Apache 2.4 preferred)
    * If using Apache, mod_rewrite should be enabled.
    * If using a web server other than apache, you will need to convert the configuration in .htaccess to configuration that your web server understands.
- MySQL >= 5.6.0 or MariaDB >= 10.1.0 database
- PHP 7.2 with dom, json, session, curl, date and pdo_mysql extensions enabled
- Composer (optional)

# Installing
After using one of the methods below to download and extract phroses to your webroot, go to a URL that your web server is setup to use (ie http://localhost/) to complete the setup.  
 
## From Artifact (Recommended)
The recommended way to install Phroses is to download and extract the [latest release](https://api.phroses.com/latest).  Keep in mind that this is a gzipped tarball.  An easy way to do this is to use wget:

```bash
wget https://api.phroses.com/latest -O phroses.tar.gz
tar -zxvf phroses.tar.gz
```

## Using Composer
You can also install phroses with composer.  If you would rather use the source files rather than the production ones provided by dist/phroses.tar.gz, just remove the --no-dev flag.  

```bash
composer create-project cythral/phroses <directory> --no-dev
```

## From Source
To install from source, simply clone the repo, install the dependencies and create the .developer file:

```bash
git clone https://github.com/cythral/phroses.git <directory>
cd <directory>
composer install
touch .developer
```

The .developer file is used to tell apache to direct requests to src/phroses.php instead of phroses.phar.  To create the phroses.phar, do: ```composer run build```
