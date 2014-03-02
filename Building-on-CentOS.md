Pre-requisites
-------
<code>
yum update<br>
yum install finger cmake patch gcc make autoconf libtool automake pkgconfig openssl-devel gettext file \  <br>
yum install pam-devel libX11-devel libXfixes-devel libjpeg-devel \ <br>
yum install flex bison gcc-c++ libxslt perl-libxml-perl xorg-x11-font-utils \ <br>
</code>


git<br>
----<br>
if 'yum install git' fails<br>
wget http://git-core.googlecode.com/files/git-1.8.0.2.tar.gz<br>
tar -zxvf git-1.8.0.2.tar.gz<br>
cd git-1.8.0.2<br>
./configure --without-tcltk<br>
make<br>
make install<br><br>

cd<br>
mkdir git<br>
cd git<br>

mkdir neutrinolabs<br>
cd neutrinolabs<br>
git clone git://github.com/neutrinolabs/xrdp.git<br><br>


xrdp server building<br>
------
<code>
cd xrdp<br>
./bootstrap<br>
./configure<br>
make<br>
make install<br><br>
</code>

X11rdp building<br>
--------
<code>
cd xorg<br>
cd X11R7.6<br>
./buildx.sh /opt/X11rdp<br>
</code>

# create the symbolic link for sesman<br>
<code>ln -s /opt/X11rdp/bin/X11rdp /usr/local/bin/X11rdp<br></code>

# start on boot<br>
<code>
cp /etc/xrdp/xrdp.sh /etc/init.d/<br>
/sbin/chkconfig --add xrdp.sh<br>
</code>
<code>
reboot
</code>