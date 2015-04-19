When performing a full build dtd-tools will create:

### DTD-Server.iso
* Based on Ubuntu Server 14.04.
* Slimmed down but with updates.
* Manual and (semi) automated install.
* Installs Apache, Mysql, PHP, Drush
* Installs a main Drupal welcome site with event specific info.
* Installs Drupal sites for all training tracks
* Native Access: OpenSSHd, Samba.
* Web Access: Gate-One, PHPFilemanX.

### DTD-Desktop.iso
* Based on Xubuntu Desktop 14.04
* Includes all of the server features.
* Works as a LiveCD environment (no local install required).
* Includes Firefox, Atom.

### DTD-Vm
* Virtual Machine templates for Virtualbox and Vmware.
* Auto installs from DTD-Desktop.iso or DTD-Server.iso

### DTD-Vagrant
* A Vagrant version of the server environment.
* Based on the default vagrant Ubuntu Server instances.

### DTD-UniServerZ
* A modified install of the UniserverZ
* Includes all tracks.

### DTD-Stick
* Includes all of the above.
* Bootable from physical machines.
* Archived training sites for use in XAMPP, Cloud or existing environment.
* Documentation: Quick start, FAQ, Step by step, troubleshooting.
* Installers for various open source tools:
    * Virtualbox (Mac, Win)
    * Putty+WinSCP (Win)
    * Portable Firefox. (Win)
    * Vagrant (Win, Mac)
    * Atom Editor (Win, Mac)
* Some sample media.

### DTD-Distro
* Torrents for the iso and usb images.
* Zsync manifests.
* RSS feeds with torrent and zsync releases.

### DTD-Builder
* Based on either DTD-Desktop or DTD-Server.
* Contains dtd-tools.
* Installs all dtd-tools requirements:
    * UCK
    * Virtualbox
    * Transmission Deamon
    * zsync
* Installs Clonezilla Live in a separate partition for USB disk creation.