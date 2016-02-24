To get started with EFIDroid, you'll need to get
familiar with [Git and Repo](http://source.android.com/source/using-repo.html).

To initialize your local repository using the EFIDroid trees, use a command like this:

    repo init -u git://github.com/efidroid/manifest.git -b master

Then to sync up:

    repo sync

The EFIDroid will require "device-tree-compiler" to make images.
Use apt-get or something like this to install.

Please see [Build system](https://github.com/efidroid/projectmanagement/wiki/%5BEFIDroid%5D-Build-system) for building instructions.