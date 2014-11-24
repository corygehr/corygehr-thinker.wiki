# Getting Started

**If you're creating a brand-new application,** you must first install [Composer](https://getcomposer.org/). Then, navigate to your web root (wherever you store your web files) and run `composer create-project thon/thinker -s dev ./{applicationDirectoryName}`. This should automatically download the required libraries. Say 'yes' when it asks to remove the existing VCS.


**If you're working an an existing project,** you can clone the repository locally, and then run `composer install` within the application's directory to download the necessary libraries.

# Configuration

There are two primary configuration files, located in app/config:

* system.ini
  * Contains the core system configuration information
* database.ini
  * Contains connection information for all databases used by the application

## system.ini

Below are all of the configuration options for *system.ini*:

* thinker_general
  * General Configuration Options
    * base_url
      * The primary URL, which doesn't include 'http'
      * Ex: localhost:8000
    * use_ssl
      * Tells if the site should use SSL 
      * true/false
    * environment
      * Application environment
      * Ex: Test, Production, Staging
    * default_section
      * Default section to load, if none is specified in the URL
      * Ex: Welcome
    * session_class
      * Session file to use
      * Ex: Open
* thinker_view
  * View settings
    * default_view
      * View class to use
      * Ex: html, json, xml
* thinker_view-html
  * Settings specific to the 'html' view
    * template
      * Template to use
      * Ex: sample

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