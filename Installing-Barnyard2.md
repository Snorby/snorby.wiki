## Introduction

We're going to use barnyard2 to tail the log file(s) of your IDS(es). The latest version can be found here: http://www.securixlive.com/barnyard2/download.php . Likewise, release notes and the latest installation guide can be found here: http://www.securixlive.com/barnyard2/docs/index.php .

## Installation

After downloading, unpack, change directories, configure with your database support, make and install. For mysql:

<pre>
tar -zxvf barnyard2*.tar.gz
cd barnyard2*
./configure --with-mysql
make
sudo make install
</pre>

For postgresql:
<pre>
tar -zxvf barnyard2*.tar.gz
cd barnyard2*
./configure --with-postgresql
make
sudo make install
</pre>

For Oracle:
<pre>
tar -zxvf barnyard2*.tar.gz
cd barnyard2*
./configure --with-oracle
make
sudo make install
</pre>


## Configure

Move the configuration file to the proper place.
<pre>
sudo cp etc/barnyard2.conf /etc/
</pre>

Edit the config file (/etc/barnyard2.conf):

config hostname: localhost -> Change to the hostname of your box (you can type `hostname` at a terminal to determine what this is).

config interface: eth0 -> Change this line to the interface you are going to listen on.

output database: alert, mysql, user=snort password=password dbname=snorby host=localhost -> Add in the proper details for this line (your database type, credentials, database name and the IP of the db server).

## Test Run

Take barnyard2 for a test run:

<pre>sudo /usr/local/bin/barnyard2 -c /etc/barnyard2.conf -G /etc/snort/gen-msg.map -S /etc/snort/sid-msg.map -d /var/log/snort -f snort.log -w /var/log/barnyard2/barnyard2.waldo</pre>

## Adding to startup


[[Back to Snorby E-Book|Snorby E-Book]]