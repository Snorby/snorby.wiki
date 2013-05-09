## Intro

OpenFPC is kickass. www.openfpc.org

## Installation

We have to take care of the dependencies first:

<pre>sudo apt-get install apache2 daemonlogger tcpdump tshark libarchive-zip-perl libfilesys-df-perl libapache2-mod-php5 php5-mysql libdatetime-perl libdbi-perl libdate-simple-perl php5-mysql libterm-readkey-perl libdate-simple-perl</pre>

To be a real NSM badass, you'll want cxtracker (http://gamelinux.github.com/cxtracker/) to support session data. The latest version should always be located here: http://github.com/gamelinux/cxtracker/tarball/master.

<pre>
tar -zxvf gamelinux-cxtracker-*
cd gamelinux-cxtracker*/src
make
cp cxtracker /usr/local/sbin/
</pre>

Download in install the latest from http://code.google.com/p/openfpc/downloads/list. The latest install docs (or screen cast) can be found here: http://www.openfpc.org/documentation/install.

After downloading, extract and install.

<pre>
tar -zxvf openfpc-*.tgz 
cd openfpc*/
sudo ./openfpc-install.sh  install
</pre>

[[Back to Snorby E-Book|Snorby E-Book]]