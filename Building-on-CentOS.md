Pre-requisites
-------
<code>
yum update<br>
yum install finger cmake patch gcc make autoconf libtool automake pkgconfig openssl-devel gettext file \  <br>
yum install pam-devel libX11-devel libXfixes-devel libjpeg-devel \ <br>
yum install flex bison gcc-c++ libxslt perl-libxml-perl xorg-x11-font-utils \ <br>
</code>


git :
----
if 'yum install git' fails
wget http://git-core.googlecode.com/files/git-1.8.0.2.tar.gz
tar -zxvf git-1.8.0.2.tar.gz
cd git-1.8.0.2
./configure --without-tcltk
make
make install

cd
mkdir git
cd git

mkdir freerdp
cd freerdp
git clone git://github.com/FreeRDP/xrdp.git
#xrdp server building
cd xrdp
./bootstrap
./configure --enable-jpeg
make
make install


#X11rdp building
cd xorg
cd X11R7.6
./buildx.sh /opt/X11rdp
# create the symbolic link for sesman
ln -s /opt/X11rdp/bin/X11rdp /usr/local/bin/X11rdp

# start on boot
cp /etc/xrdp/xrdp.sh /etc/init.d/
/sbin/chkconfig --add xrdp.sh
reboot