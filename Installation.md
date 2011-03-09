**Git**

You will first need to install the Git version control system on your machine, in order to download the popHealth source code packages.  Instructions for installing Git on your system are available here http://git-scm.com/

**Mongo**

popHealth requires the use of the MongoDB open source, document-based database.  To use popHealth, you will need to have installed MongoDB 1.6.* or higher prior to downloading the popHealth code.  Instructions for installing MongoDB are available here http://www.mongodb.org/downloads  You should also ensure the Mongo 'bin' directory is in your PATH.

**Ruby 1.9.2**

popHealth requires the use of the Ruby 1.9.2 or higher programming language.  Instructions for installing Ruby are available here

**Rails 3**

popHealth requires the use of the Rails 3 framework to support the popHealth web application.  To install Instructions for installing Ruby are available here

Once you have installed all the dependancy utilities, you will need to install Bundler, the

gem install bundler



Checkin changes to your local repository
	git commit -a -m "Description of changes"

Push changes back to your repository on GitHub
	git push




```bash
cd measures
export DB_NAME=pophealth-development
bundle exec rake mongo:reload_bundle
bundle exec rake patient:random[500]
bundle exec rake mongo:seed_cache[2010,12,31]
```




