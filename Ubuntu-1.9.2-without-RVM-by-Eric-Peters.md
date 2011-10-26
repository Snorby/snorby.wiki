                                                                     
                                                                     
                                                                     
                                             
Let’s install Ruby 1.9.2 and Rails 3 stable on Ubuntu. I’m going to use just one Ruby version so I'm not going to use RVM (Ruby Version Manager) and this will be built from source. This is valid for Ubuntu 10.04, 32 bit. And possibly (not tested) on 64bit and older versions. 

-- Updated doc for Ubuntu 11.04, ruby 1.9.2 p290 -- jbc

We are going to need to install required files to compile Ruby 
<pre>sudo apt-get install gcc g++ build-essential libssl-dev libreadline5-dev zlib1g-dev linux-headers-generic libsqlite3-dev libxslt-dev libxml2-dev imagemagick libmysqlclient-dev libmagick9-dev git-core mysql-server wkhtmltopdf git</pre> 
Now download Ruby 1.9.2 sources, unpack them and install: 
<pre>sudo wget ftp://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.2-p290.tar.gz
tar -xvzf ruby-1.9.2-p290.tar.gz
cd ruby-1.9.2-p290/
sudo ./configure --prefix=/usr/local/ruby && sudo make &amp;&amp; sudo make install</pre> 
Add path to binary Ruby files.&nbsp;You need to add in the PATH variable that path - /usr/local/ruby/bin, should look something like this: 
<pre>sudo nano /etc/environment

PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/ruby/bin"</pre> 
Then run the source command for the file /etc/environment to apply changes. 
<pre>source /etc/environment</pre> 

Now create a symbolic link for ruby and gem program 
<pre>sudo ln -s /usr/local/ruby/bin/ruby /usr/local/bin/ruby

sudo ln -s /usr/local/ruby/bin/gem /usr/bin/gem</pre> 
Ruby 1.9.2 already includes Rubygems, so you do not have to install it. 

Check that Ruby is installed properly:&nbsp;You should see something like this:''ruby 1.9.2p290 (2011-07-09 revision 32553) [i686-linux]&nbsp;'' 
<pre>ruby -v</pre> 

Now install the required gem packages, including Rails 3.: 
<pre>sudo gem install tzinfo builder memcache-client rack rack-test erubis mail text-format bundler thor i18n sqlite3-ruby rdoc

sudo gem install rack-mount --version=0.4.0

sudo gem install rails --version 3.0.0</pre> 
Check Rails version: 
<pre>rails -v</pre> 
You should see the version number 3.0.0. Otherwise, try to execute command source /etc/environment and enter rails -v command once again. 

<br> 

Change to the directory one-level higher than where you want to place Snorby files (i.e.: I put my instance of Snorby in /usr/local/src/). Then download the latest bleeding edge release via git.
<pre>git clone git://github.com/Snorby/snorby.git</pre> 

In this case, git will now download all source code files into the directory /usr/local/src/snorby/.

Noob Comment by Praxi: I made a directory called snorby, changed to that directory, then ran the git command (with a sudo of course), git downloaded it to my directory as a directory.  I ended up with /var/www/apps/snorby/snorby/

Change into the snorby directory that you just cloned from git.
<pre>cd snorby</pre>

Install Gem dependencies (we already installed bundler earlier) 
<pre>bundle install
</pre>

Edit the Snorby database configuration file with the correct information.
<pre>gedit config/database.yml</pre>

Edit the Snorby configuration file, this should be self&nbsp;explanatory. 
<pre>gedit config/snorby_config.yml</pre>

Edit the Snorby mail configuration file.
<pre>gedit config/initializers/mail_config.rb</pre>

Make sure there is only one version of the&nbsp;i18n gem installed. We will want to remove the 0.5.0 version. 
<pre>sudo gem uninstall i18n

Select gem to uninstall:
1. i18n-0.4.2
2. i18n-0.5.0
3. All versions
&gt; 2
Successfully uninstalled i18n-0.5.0

</pre> 
Edit snorby/script/rails and change the first line to match your enviroment: eg.. 

gedit script/rails 

For my enviroment I replaced the first line&nbsp; 
<pre>#!/usr/bin/env ruby</pre> 
with 
<pre>#!/usr/local/ruby/bin/ruby
</pre> 

Run The Snorby Setup 
<pre>rake snorby:setup</pre>

Note: If you get:

<pre>$ rake snorby:setup
(in /usr/local/src/snorby)
rake aborted!
no such file to load -- openssl</pre> 

I had to run:

<pre>cd ~/ruby-1.9.2-p290/ext/openssl
ruby extconf.rb
make
sudo make install
</pre>
Note: If you get the following error: No such file or directory - /root/snorby/tmp/snorby_packaged_uncompressed.js Create the following directories in the Snorby root dir: log/ &amp; tmp/ 
<pre>mkdir log

mkdir tmp</pre>

Note: If you get the warning "Jammit Warning: Asset compression disabled -- Java unavailable" you probably don't have a JRE installed. An easy fix is to install one.
<pre>sudo apt-get install default-jre-headless</pre>

Note: If you get the error "uninitialized constant Rake::DSL" it appears to be something that was fixed in rake version 0.9.2. Installing the more current version of rake will fix that.
<pre>sudo gem install rake --version 0.9.2</pre>

Once all options have been configured we can now try and start it up. From the base Snorby dir run: 
<pre>rails s
</pre> 

You should now be able to log in. The default username is "snorby@snorby.org" and the default password is "snorby".

Make sure you start the Snorby Worker from the Administration page. Or if that fails to start the worker, we can start it by hand by a couple ways listed bellow. 
<pre>
ruby script/delayed_job start
rails runner 'Snorby::Jobs::SensorCacheJob.new(false).perform; Snorby::Jobs::DailyCacheJob.new(false).perform'
</pre>  
or 
<pre>rails c
Loading development environment (Rails 3.0.3)
irb(main):001:0&gt;Snorby::Worker.start
irb(main):002:0&gt;Snorby::Jobs::SensorCacheJob.new(false).perform;
irb(main):003:0&gt;Snorby::Jobs::DailyCacheJob.new(false).perform 
</pre> 

Note: If your sensor is not listed under sensors restart Snort and it should show up.

[[Back to Snorby E-Book|Snorby E-Book]]