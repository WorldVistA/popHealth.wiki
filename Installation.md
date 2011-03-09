# Dependencies

## Git

You will first need to install the Git version control system on your machine, in order to download the popHealth source code packages.  Instructions for installing Git on your system and platform are available [[here|http://git-scm.com/]]

##MongoDB

popHealth requires the use of the MongoDB open source, document-based database.  To use popHealth, you will need to have installed MongoDB 1.6.* or higher prior to downloading the popHealth code.  Instructions for installing MongoDB are available [[here|http://www.mongodb.org/downloads]].  

As part of the setup process of MongoDB, you should also ensure the Mongo 'bin' directory is in your operating system's PATH environment variable.

##Ruby 1.9.2

popHealth requires the use of the Ruby 1.9.2 or higher programming language.  Instructions for installing Ruby are available [[here|http://www.ruby-lang.org/en/downloads/]]

##Rails 3

popHealth requires the use of the Rails 3 framework to support the popHealth web application.  Depending on your operating system, and current version of Rails previously installed on your system, the instructions for installing or upgrading to Rails3 are available [[here|http://edgeguides.rubyonrails.org/3_0_release_notes.html]]

Additionally, while not required, the popHealth team strongly recommends the use of the Ruby Version Manager (RVM).  Instructions for installing RVM are available [[here|http://rvm.beginrescueend.com/]].

##Bundler

Once you have installed all the dependency utilities, you will need to install Bundler, the application dependency management tool.  To install Bundler, run the following command:

```bash
gem install bundler
```

##JRuby

An optional utility that you may need to install if you are going to import C32 patient records is the Java implementation of the Ruby programming language, JRuby.  To install JRuby on your operating system, instructions are available [[here|http://www.jruby.org/]].  

popHealth has been tested with JRuby 1.5.6.

#popHealth Software

Once you have installed of the dependency utilities and libraries, you will be able to download and install the popHealth software source code.  There are two core modules which you will need to install to get popHealth up and running.  These are the quality measure definitions, and the popHealth web application.  An overview and installation instructions for installing these software modules is detailed below.

##Quality Measure Definitions

All of the popHealth Quality Measure Definitions are defined in a separate repository.  To begin the process of downloading and installing popHealth, you should first download the measure definitions from the associated measures repository.

```bash
git clone git://github.com/pophealth/measures.git
```

If you intend on making any contributions to the popHealth project, you will be required to use a fork of the popHealth Git repository.  To do this, you will need to create an account on GitHub, and create a fork of the measure repository.  Instructions for creating a GitHub account are available [[here|http://help.github.com/]].  Once you have created a GitHub account, you will be able to create a fork of of the measure repository off of the repository website [[here|https://github.com/pophealth/measures]]

Additionally, you should ensure that all of the latest dependencies for the measures, have been managed and installed by bundler.  To do this, change your file system directory to the new measures repository and issue the following command on your console:

```bash
cd measures
bundle install
```

To run the unit tests associated with the measures issue the following command on your console:

```bash
bundle exec rake spec
```

##popHealth Web Application

Once you have installed the Quality Measure Definitions, you will need to install the popHealth application to view an report your results from popHealth.  To begin the process of downloading and installing popHealth, you should first download the measure definitions from the associated measures repository.

```bash
git clone git://github.com/pophealth/popHealth.git
```

If you intend on making any contributions to the popHealth project, you will be required to use a fork of the popHealth Git repository.  To do this, you will need to create an account on GitHub, and create a fork of the popHealth repository.  Instructions for creating a GitHub account are available [[here|http://help.github.com/]].  Once you have created a GitHub account, you will be able to create a fork of of the popHealth repository off of the repository website [[here|https://github.com/pophealth/popHealth]]

Additionally, you should ensure that all of the latest dependencies for the measures, have been managed and installed by bundler.  To do this, change your file system directory to the new measures repository and issue the following command on your console:

```bash
cd popHealth
bundle install
```

To run the unit tests associated with the measures issue the following command on your console:

```bash
bundle exec rake spec
```

##C32 Importer

There is a separate utility package that allows users to inspect, analyze and upload C32 records to the popHealth system.  This package is optional, and currently only needed for users who want to work with C32 records.  To download this repository, issue the following command:

```bash
git://github.com/pophealth/pilot-toolkit.git
```

#Testing and Startup

##Startup MongoDB

You will need to ensure that your MongoDB database is running on your system.  To startup the MongoDB daemon, assuming you have setup your PATH environment variable correctly, you should be able to run the following command from your console:

```bash
mongod
```

To verify that your instance of MongoDB is working, you should be able to open up another console, and type in the following command:

```bash
mongo
```

Which should return the following result:

```bash
MongoDB shell version: 1.6.5
connecting to: test
> 
```

If you are using popHealth in an operational setting with live patient records, we strongly advise users to change the user name and password credentials on your MongoDB server, to prevent accidental or malicious use of the patient data in your instance of popHealth.  Instructions for configuring stronger security relating to user name and password credentials are available via the MongoDB [[website|http://www.mongodb.org/]].

##Test Patient Records

On the measures repository, there are several utilities to allow for testing the popHealth software, and for generating randomized test patient records to ensure that the popHealth database, web application, and measure definitions are properly working.  To perform this test, and generate 500 patient records with a reporting period ending on December 31, 2010, issue the following commands over your console:

```bash
cd measures
bundle install
bundle exec rake mongo:reload_bundle
bundle exec rake patient:random[500]
bundle exec rake mongo:seed_cache[2010,12,31]
```

##popHealth Web Application

Once you have updated your MongoDB database with test data, you will need to starup

```bash
cd popHealth
bundle install
rails server
```

When the popHealth web application startup scripts have finished, you should open up a web browser (FireFox 3.5 or higher, Internet Explorer IE 7 or higher, and Safari 4 or higher).  For more information about browser compatibility with the popHealth web application view the FAQ section on the popHealth website [[http://projectpophealth.org/faq.html#browsers]]

##Populating C32 Records

If you plan on importing patient records that have been represented via the C32 XML format, you should have collected all of your patient records and placed them in a directory on your system's file system.  Once you have completed this task, you can begin the process of importing the C32 data into popHealth.  You will need to have installed the measures repository, and the popHealth web application prior to starting this.  Additionally, you should have your instance of the popHealth web application up and running before starting this process.

This component of the project needs to be run using [[JRuby|http://jruby.org/]]. This allows for easy XML schema validation and running XSLT on any platform. This project also uses and distributes .jar files for working with XML via [[Saxon|http://saxon.sourceforge.net/]]. To make sure that you can run the code correctly, you must set a CLASSPATH environment variable to ensure that Saxon is loaded into the execution environment. This can be done by issuing the following command:

```bash
export CLASSPATH=jars/saxon9.jar:jars/saxon9-dom.jar
```

Once you have done that, and assuming you have installed and verified that JRuby has been properly setup, you can start the C32 importer user interface via the following command:

```bash
jruby lib/start_importer.rb
```

Once the popHealth C32 importer user interface starts up, you should select a directory from the file menu where all of your C32 XML files have been exported.  Once you have selected this directory, all of the files in that directory will be displayed in the C32 importer user interface.  You can now select the "Play" button on the bottom of the user interface.  Each C32 record in the directory will be analyzed for compliance against the C32 standard, and uploaded to the popHealth database via a RESTful service on the web application.

After all the C32 records have been uploaded to the popHealth database, you should be able to view the web application by starting up a browser and visiting [[http://127.0.0.1:3000]]. 

##Populating CCR Records
