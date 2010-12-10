This document is intended to provide direction on how to install Snorby 2.0 (Snort IDS front end) on a clean install of CentOS 5.5 64-bit. It is assumed that Apache and MySQL are already available on the system, including their respective devel packages. We're using mod_passenger (mod_rails) with Apache to make Snorby accessible via the browser. 

**Requirements:**
   Apache, MySQL, Snort, Barnyard2
**Package pre-reqs:**
   gcc, openssl, openssl-devel, fontconfig-devel, libtool-ltdl-devel, xz, 

**ImageMagick**
Due to the CentOS repos having a fairly old version of ImageMagick we'll need to pull down ImageMagick and it's associated devel package directly from imagemagick.org:
wget http://www.imagemagick.org/download/linux/CentOS/x86_64/ImageMagick-6.6.6-3.x86_64.rpm
wget http://www.imagemagick.org/download/linux/CentOS/x86_64/ImageMagick-devel-6.6.6-3.x86_64.rpm

Install the ImageMagick packages via YUM to resolve dependencies:
yum install ImageMagick-6.6.6-3.x86_64.rpm ImageMagick-devel-6.6.6-3.x86_64.rpm –nogpgcheck