This is the main tutorial for the THINKer Framework. _It may take up to 30 minutes to complete._

It assumes that you have a general knowledge of PHP and MySQL. You should already have [XAMPP](https://www.apachefriends.org/index.html) or another program installed to be your web server and database. I recommend installing [MySQL Workbench](http://www.mysql.com/products/workbench/) for database design. Follow the instructions on the [Installation](https://github.com/penn-state-dance-marathon/thon-thinker/wiki/Installation/) page of this wiki if you haven't already.

Let's start off development by creating a form to register an Organization for THON. There are many steps involved in this process:

1. Determine what data you need to collect
2. Build the database table(s)
3. Create the Model(s)
4. Create a Controller to handle the data
5. Create the components to display the form to a user
6. Test the project

####1. Determine What Data You Need To Collect

The first step in any project of this type is figuring out exactly what you should be collecting. For our purposes, you need to grab the following items:

* Organization Name
* Organization Type
  * This can be: Independent Couple, General, Special Interest, or Greek
* Primary Contact Name
* Primary Contact Email
* Primary Contact Phone Number

It's also always a good idea to record the date/time of when the submission was made, along with when it was last updated. We also want to have our own space to record our comments and whether or not we're accepting the submission.

####2. Build the Database Tables(s)



####3. Create the Model(s)

####4. Create a Controller

####5. Build the View Components

####6. Test the Project

####Final Notes

In practice, this could work if you only plan on having a few small sign-up forms here and there, but over time, creating new Models and Controllers for different submission forms becomes tedious and can add a lot of crud to an application. The material presented in this tutorial is helpful to gain an understanding of the different features of THINKer, but if your aim is a bunch of submission forms then you're better off creating your own form builder (not covered in this wiki).