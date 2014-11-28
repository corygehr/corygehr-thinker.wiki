**If you're creating a brand-new application,** you must first install [Composer](https://getcomposer.org/). Then, navigate to your web root (wherever you store your web files) and run `composer create-project thon/thinker -s dev ./{applicationDirectoryName}`. This should automatically download the required libraries. Say 'yes' when it asks to remove the existing VCS.


**If you're working an an existing project,** you can clone the repository locally, and then run `composer install` within the application's directory to download the necessary libraries.

# Configuration

There are two primary configuration files, located in shared/config:

* system.ini
  * Contains the core system configuration information
* database.ini
  * Contains connection information for databases used by every application

Each of these has a 'configtemplate' to accompany it in this directory, which can be used as a fallback or to customize your installation further.

## system.ini

Below are all of the configuration options for *system.ini*:

* core
  * Primary System Configuration Options
    * application
      * The default application to load.
      * Ex. thinkerfw
    * environment
      * Application environment
      * Ex: Test, Production, Staging
* applications
  * This is where you register every application being used by the framework, along with its entry point. The entry point is typically the domain or IP address which selects the application, and the right side of the '=' is the name of the directory where the application resides within the framework's root.
  * In most cases, you'll just have one application. The only time you'll want more than one is if you want an additional application which shares much of the functionality as the original, but you want to access it differently (ex. a site that has an internal and external portal).
  * Ex.
    * localhost = thinkerfw-internal
    * localhost:8000 = thinkerfw-external

## database.ini

Each bracketed section in the ini is considered a separate connection. All database connections used should appear here.

* driver
  * Database Application (must be supported by PDO)
  * Ex: mysql
* host
  * Hostname of database
  * Ex: localhost
* port
  * Port for database application
  * Ex: 3306
* user
  * Username for connection
  * Ex: thinker
* password
  * Password for connection
* schema
  * Schema (database) to use by default
  * Ex: thinker
* auto_connect
  * Automatically connect to this database on page load
  * true/false
  * Use this if the database connection needs to be used by a majority of the pages on the site