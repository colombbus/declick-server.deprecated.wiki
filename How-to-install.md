# Installation

##  Get composer

### Linux
  * In main directory `declick-server`, run the command : 
  * `curl -sS https://getcomposer.org/installer | php`
  * then `php composer.phar install`
  * Prepare informations like DB password, mail of server admin, etc.

### Windows
* WARNING : NO ACCENT IN DIRECTORY PATH
* Set PHP home in Environmental variables
  * Computer > Properties > Systems settings > Environment variables
  * Then add to `PATH` : `C:\wamp\bin\php\php5.x.xx`
* then run :
    * `C:\Users\username>cd C:\bin`
    * `C:\bin>php -r "readfile('https://getcomposer.org/installer');" | php`

  Or it is possible to run [Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)
  * but files are installed in `C:\ProgramData\ComposerSetup\bin`
* Add the apache module `php_openssl.dll` : 
  * Find `php.ini` (C:\wamp\bin\php\php5.x.xx) 
  * uncomment `php_openssl.dll` by removing `;`

More informations about `composer.phar` and `vendor` [here](http://symfony.com/fr/doc/current/book/installation.html#installation-updating-vendors)

## Upgrade vendors

### with `composer.phar`
  * Open a console and find the right directory like `cd C:\declick-server`
  * Then `php composer.phar update`

## Auto install (beta version)
  * run `http://localhost/declick-server/web/config.php`

## Manual install

### Create a DB 
####with php
  * `php app/console doctrine:database:create`

#### with PHPmyAdmin
  * Create a DB (i.e. `declickdb`)

### Init ACL
  * `php app/console init:acl`

### Update Doctrine schema
  * `php app/console doctrine:schema:update --force`

### Create super admin
  * `php app/console fos:user:create --super-admin`

### Translations 

  * `php app/console translation:update --force fr DeclickCoreBundle`

### Export assets

  * `php app/console assets:install`

### In Declick-client 

  * Create `config.json` in `js/declick/resources/` based on `config.json.dist`

### Wamp tweaks 

#### .htaccess

  * Remove the `.htaccess` in `declick-server/web`

#### Alias `declick-server`

  * Important : create first with menu option > notification area in taskbar > Left click on 'W' icon > Apache > Directory alias > Add an alias

    1. Write 'declick-server' (no copy/paste working)

    2. Then (no copy/paste working again !) write path to declick-server (with \ symbol)

      ie : `C:\Users\<USERNAME>\Documents\NetBeansProjects\declick-server `

    3. Then open `C:\wamp\alias\declick-server.conf` and edit it 

into: 

    Alias /declick-server/ "C:\Users\<USERNAME>\Documents\NetBeansProjects\declick-server/"
     
    <Directory "C:\Users\<USERNAME>\Documents\NetBeansProjects\declick-server/">
            Options Indexes FollowSymLinks MultiViews
            AllowOverride None
            Require all granted
    </Directory>

#### Alias `declick-client`
  * Do the same as `declick-server̀` alias

THEN RESTART ALL SERVICES

#### Warning: SessionHandler::read(): open

Add in `config.yml`: 

    framework:
        session:
            handler_id: session.handler.native_file
            save_path: "%kernel.root_dir%/sessions"

#### Non-existent service "fos_user.doctrine_registry"

On this error: 

You have requested a non-existent service "fos_user.doctrine_registry"

Add in `config.yml`:

    services:
        fos_user.doctrine_registry:
            alias: doctrine
