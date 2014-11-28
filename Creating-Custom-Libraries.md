_This page assumes you have a higher-level understanding of web development, so there isn't much detail here beyond higher-level concepts to keep in mind. Libraries can be highly unique, so only proceed if you know what you're doing!_

Before creating a new library you should search Google to see if a library has already been created for the functionality you need. It's always better to work smarter than harder!

There are advantages to creating your own library though. For instance, you have much greater control over the functionality, and you can quickly fix bugs as they appear if they come from the library itself. However, it can be a daunting task as well, and you need to keep a higher-level of abstraction in mind when doing so, as you should be trying to create a library that any project could utilize.

###Organization

Take a look at the vendor/thon/thon-thinker-lib directory in the THINKer Framework for an idea on how to organize the library itself. You'll need a 'src' folder which contains all of the source files, and a 'tests' folder which contains unit tests.

The root directory also needs to contain a composer.json file, which describes what the library's purpose is and lists dependencies. It can also allow you to add the classes to Composer's autoloading functionality, which makes it even easier for projects to integrate its contents.

###Testing

**ALWAYS** add unit tests to your libraries. Since multiple projects could be using them, it's important to ensure that you don't introduce bugs that could break a bunch of projects when you need to make changes. Use Travis-CI to automatically run these tests when you commit changes.


###Publishing

If you wish to use your library with Composer (recommended), you need to contain it in its own separate public repository. Then, you can submit it to [Packagist](https://packagist.org/) which is Composer's massive repository of projects and libraries.

Once you submit the library, it may take up to ten minutes for Composer to recognize it and begin installing it into your projects.