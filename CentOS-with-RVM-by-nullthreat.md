Quick Notes: Snorby2 Install CentOS

- yum install libxml2 libxml2-devel libxslt libxslt-devel jasper-devel libtool-ltdl
- Install ImageMagick
	- wget http://centos.karan.org/el5/misc/testing/i386/RPMS/ImageMagick-6.6.0.2-8.el5.kb.1.i386.rpm
	- rpm -i ImageMagick-6.6.0.2-8.el5.kb.1.i386.rpm 
	- wget http://centos.karan.org/el5/misc/testing/i386/RPMS/ImageMagick-devel-6.6.0.2-8.el5.kb.1.i386.rpm
	- rpm -i ImageMagick-devel-6.6.0.2-8.el5.kb.1.i386.rpm

- Add user
	- adduser snorby (as root)
	- passwd snorby (as root)
- Install new ruby
	- bash < <( curl http://rvm.beginrescueend.com/releases/rvm-install-head )
	- rvm install 1.9.2
	- rvm use ruby-1.9.2-p0 --default
	- add "if [[ -s "$HOME/.rvm/scripts/rvm" ]]  ; then source "$HOME/.rvm/scripts/rvm" ; fi" to the end of ~/.bashrc
	
- Git snorby2.0.0.pre
	-git clone git://github.com/Snorby/snorby.git
	-git pull
- Install Bundler
	- gem install bundler
- Bundle Install
- Edit the database config file
	- vi ./config/database.yaml
		NOTE: Enclose password in "
- mkdir log (in snorby root)
- mkdir tmp (in snorby root)
- rake snorby:setup
- Edit snorby config
	- vi config/snorby_config.yml
- rake snorby:refresh
- rails s -e production -p 8080
- Browse to http://{IP ADDRESS}:8080
- login with username 'snorby@snorby.org' and password 'password'


Modify Snort to output to the snorby database