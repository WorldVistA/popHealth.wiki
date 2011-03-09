**Dependencies**

***Git***

You will first need to install the Git version control system on your machine, in order to download the popHealth source code packages.  Instructions for installing Git on your system are available at [[http://git-scm.com/]] 

***Mongo***

popHealth requires the use of the MongoDB open source, document-based database.  To use popHealth, you will need to have installed MongoDB 1.6.* or higher prior to downloading the popHealth code.  Instructions for installing MongoDB are available at [[http://www.mongodb.org/downloads]].  You should also ensure the Mongo 'bin' directory is in your PATH.

***Ruby 1.9.2***

popHealth requires the use of the Ruby 1.9.2 or higher programming language.  Instructions for installing Ruby are available at [[http://www.ruby-lang.org/en/downloads/]]

***Rails 3***

popHealth requires the use of the Rails 3 framework to support the popHealth web application.  Instructions for installing Rails3 are available here

***Bundler***

Once you have installed all the dependency utilities, you will need to install Bundler, the application dependency management tool.  To install Bundler, run the following command:

```bash
gem install bundler
```

**popHealth Code**

***Quality Measure Definitions***

***popHealth Web Application***

Once you have installed the Quality Measure Definitions, and popHealth, you will

***C32 Importer***

https://github.com/pophealth/pilot-toolkit

***Startup MongoDB***

You will need to ensure that your MongoDB database is running on your system.  Additionally, if you are using popHealth in an operational setting, with live patient records, we advise users to change the user name and password credentials on your MongoDB server, to prevent accidental or malicious use of the patient data in your instance of popHealth.

***Populating Test Patient Records***

```bash
cd measures
export DB_NAME=pophealth-development
bundle exec rake mongo:reload_bundle
bundle exec rake patient:random[500]
bundle exec rake mongo:seed_cache[2010,12,31]
```

***Populating Live C32 Records***

***Populating Live C32 Records***

