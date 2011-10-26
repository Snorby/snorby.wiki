Quick Note: The latest install instructions can always be found here: https://wiki.quadrantsec.com/bin/view/Main/SaganHOWTO

## Prereq

Use apt to download libpcre (required by Sagan) and dumbnet (required for unified2 logging, so required for use with Snorby).
<pre>apt-get install libpcre3-dev libpcre3 libdumbnet1 libdumbnet-dev</pre>

## Suggested prereq

The Sagan team suggests using liblognorm. While they state it's available for Debian through apt, the suggested method is using git.

If you decide to install this, you'll need to run the following command for the command snippet that follows in this section:

<pre>sudo apt-get install autoconf</pre>

Here's from the liblognorm website (https://wiki.quadrantsec.com/bin/view/Main/LibLogNorm, which was taken from http://www.liblognorm.com/help/first-steps-using-liblognorm/):

In order to install from the 'git' resource, open a terminal and enter these commands in this order:
<pre>
git clone git://git.adiscon.com/git/libestr.git
cd libestr
autoreconf -vfi
./configure --libdir=/usr/lib --includedir=/usr/include
make
sudo make install
cd .. 
# Now one to libee
git clone git://git.adiscon.com/git/libee.git
cd libee
autoreconf -vfi
./configure --libdir=/usr/lib --includedir=/usr/include
make
sudo make install
cd ..
# Now on to liblognorm
git clone git://git.adiscon.com/git/liblognorm.git
cd liblognorm
autoreconf -vfi
./configure --libdir=/usr/lib --includedir=/usr/include
make
sudo make install
</pre>
## Download and Unpack

Download the latest from http://sagan.softwink.com/download/ (this should be http://sagan.softwink.com/download/sagan-current.tar.gz). 

Run <pre>tar -zxvf sagan-current.tar.gz && cd sagan-0.2.0/</pre>

## Installation

<pre>./configure && make && sudo make install</pre>

[[Back to Snorby E-Book|Snorby E-Book]]