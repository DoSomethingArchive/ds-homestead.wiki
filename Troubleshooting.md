- **Problem:** My Homestead applications can't contact each other (for example, Aurora or Voting App trying to talk to local Northstar instance).

  **Solution:**

    1) Add that domain to your Homestead box's `/etc/hosts` file, for example `127.0.0.1 northstar.dev`.


- **Problem:** `vagrant up` results in an NS_ERROR_FAILURE

        There was an error while executing `VBoxManage`, a CLI used by Vagrant
        for controlling VirtualBox. The command and stderr is shown below.

        Command: ["hostonlyif", "create"]

        Stderr: 0%...
        Progress state: NS_ERROR_FAILURE
        VBoxManage: error: Failed to create the host-only adapter
        VBoxManage: error: VBoxNetAdpCtl: Error while adding new interface: failed to open /dev/vboxnetctl: No such file or directory

        VBoxManage: error: Details: code NS_ERROR_FAILURE (0x80004005), component HostNetworkInterface, interface IHostNetworkInterface
        VBoxManage: error: Context: "int handleCreate(HandlerArg*, int, int*)" at line 68 of file VBoxManageHostonly.cpp

  **Solution:**

    `$ sudo /Library/StartupItems/VirtualBox/VirtualBox restart`

- **Problem:** `vagrant up` results in an error "Failed to mount folders in Linux guest"

        Failed to mount folders in Linux guest. This is usually because
        the "vboxsf" file system is not available. Please verify that
        the guest additions are properly installed in the guest and
        can work properly. The command attempted was:

        mount -t vboxsf -o uid=`id -u vagrant`,gid=`getent group vagrant | cut -d: -f3` /vagrant /vagrant
        mount -t vboxsf -o uid=`id -u vagrant`,gid=`id -g vagrant` /vagrant /vagrant

  **Solution:**

    1) Ensure the vbguest plugin is installed: `$ vagrant plugin install vagrant-vbguest`

    2) Then both of the links below point to potential solutions. The one in particular that has worked in our case is:

      $ wget http://dlc.sun.com.edgesuite.net/virtualbox/4.3.12/VBoxGuestAdditions_4.3.12.iso
      $ sudo cp VBoxGuestAdditions_4.3.12.iso /Applications/VirtualBox.app/Contents/MacOS/VBoxGuestAdditions.iso

    - https://github.com/mitchellh/vagrant/issues/3341
    - http://stackoverflow.com/a/22723807/2912240

- **Problem:** I've changed my .yaml file and now I get "No input file specified." when going to an app's path in the browser

  **Solution:**

  Try destroying your vagrant box and then bringing it back up again.

  ```
  $ vagrant destroy
  $ vagrant up
  ``` 