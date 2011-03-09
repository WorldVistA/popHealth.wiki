== Instructions for setting up popHealth ==

=== Git ===

You will first need to install the Git version control system on your machine, in order to download the popHealth source code packages.  Instructions for installing Git on your system are available here http://git-scm.com/

=== Mongo ===

popHealth requires the use of the MongoDB open source, document-based database.  To use popHealth, you will need to have installed MongoDB 1.6.* or higher prior to downloading the popHealth code.  Instructions for installing MongoDB are available here http://www.mongodb.org/downloads  You should also ensure the Mongo 'bin' directory is in your PATH.

=== Ruby ===

popHealth requires the use of the MongoDB open source, document-based database.  To install popHealth, you will need to install MongoDB 1.6.* or higher.  Instructions for installing MongoDB are available here http://www.mongodb.org/downloads  You should also ensure the Mongo 'bin' directory is in your PATH.

If you haven't already, installed ruby 1.9.2 and rails 3, install those via RVM
	http://rvm.beginrescueend.com/rvm/install/

If you are using RVM, use Ruby 1.9.2 and Rails 3 for you console
	rvm use --create 1.9.2@rails3

... or if you are using RVM, and want to default to Ruby 1.9.2 and Rails 3 by default:
	rvm 1.9.2@rails3 --default

Install bundler http://gembundler.com/
	gem install bundler

Clone your QME repository from GitHub
	git clone git@github.com:saulkravitz/quality-measure-engine.git

Go into that directory
	cd quality-measure-engine/

Change to your 'develop' branch
	git checkout develop

Updating bundle
	bundle update

Setup remote repositories:
	git remote add rob http://github.com/rmccready/quality-measure-engine.git
       git remote add andy http://github.com/eedrummer/quality-measure-engine.git
       git remote add marc http://github.com/hadleynet/quality-measure-engine.git
       git remote add ruslan http://github.com/rnabioullin/quality-measure-engine.git
       git remote add kacey http://github.com/koreal/quality-measure-engine.git

Fetch and merge rob's code locally:
	git fetch rob
	git merge rob/develop

Check status of local changes
	git status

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




