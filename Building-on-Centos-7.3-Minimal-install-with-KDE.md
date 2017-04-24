# Centos Setup

## Update centos and install KDE
  ```bash
  yum update -y
  yum groupinstall -y 'KDE' 'X Windows System'
  ```

## Install Dev tools
  ```bash
  yum groupinstall -y 'Developer Tools'
  ```

## Set Graphical Target
  ```bash
  systemctl set-default graphical.target
  ```

# XRDP Components

## Pre-reqs
  ```bash
  yum update -y`
  yum install -y finger cmake patch gcc make autoconf libtool automake pkgconfig openssl-devel gettext file pam-devel libX11-devel libXfixes-devel libjpeg-devel flex bison gcc-c++ libxslt perl-libxml-perl xorg-x11-font-utils xmlto-tex git libXrandr-devel nasm xorg-x11-server-devel xorg-x11-server-Xorg
  ```

## Get Source
  ```bash
  cd ~
  mkdir git
  cd git
  mkdir neutrinolabs
  cd neutrinolabs
  git clone --recursive https://github.com/neutrinolabs/xrdp.git
  git clone https://github.com/neutrinolabs/xorgxrdp.git
  ```

## Build XRDP server
  ```bash
  cd xrdp
  ./bootstrap
  ./configure
  make
  make install
  cd ..
  ```

## Build XorgXrdp
  ```bash
  cd xorgxrdp
  ./bootstrap
  ./configure XRDP_CFLAGS=-I~/git/neutrino/xrdp/common XRDP_LIBS=" "
  make
  make install
  ```

## Update Service files
  You'll need to edit the systemd service files to point to the installed location.
  * `/usr/lib/systemd/system/xrdp.service`
  * `/usr/lib/systemd/system/xrdp-sesman.service`
  * Edit the lines that start with the following:
    * `ExecStart=`
    * `ExecStop=`
    * Change the path so it points to `/usr/local/sbin/<executible> <params>`

## Enable services to start on boot and start services
  ```bash
  systemctl enable xrdp
  systemctl enable xrdp-sesman
  systemctl start xrdp-sesman
  systemctl start xrdp
  ```

## Allow 3389 through firewall
  ```bash
  firewall-cmd --permanent --add-port=3389/tcp
  firewall-cmd --permanent --add-port=3389/udp
  firewall-cmd --reload
  ```

You should now be able to connect to the RDP session.

You may see a request for privledged access for the service Colord on login.  To work around the issue see https://bugzilla.redhat.com/show_bug.cgi?id=1149893#c13