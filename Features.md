Some of the most notable features:
* Built-in functionality for unit tests
  * Travis-CI integration
* Multiple-application integration
  * You can create more than one application under a single instance of this framework, which is useful in situations where you need to share code across applications.
    * The best example is an application that requires an internal, and external portal. You could also easily create an API from this model
  * The applications can share pretty much anything: database connections, controllers, models, etc.
* Composer integration
  * Composer packages can easily be integrated into an application created with THINKer, so you can implement other libraries to make your job easier, OR create other libraries which can be shared across other THINKer instances (or even other frameworks!)
* Flexibility
  * THINKer is very lightweight, so you can easily tweak it to fit your needs without worrying about how other modules will integrate