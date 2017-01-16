For information about using Dreambox in your project, see [Getting Started][getting_started].

## Build with Vagrant

This project makes use of [Vagrant's Multi-Machine feature](https://www.vagrantup.com/docs/multi-machine/). I recommend using the [Vagrant::Ghost](https://github.com/10up/vagrant-ghost) plugin to help manage the host names for these test builds.

### Test build

Build the `test` machine to test the provisioner, added features, etc. This builds a production-ready version of Dreambox for testing updates.

```shell
# The test VM is the primary machine
# No need to specify by name
vagrant up
# To SSH into the test box
vagrant ssh
```

**host**: <http://dreambox.test>

### Development build

Build the `dev` machine to install or troubleshoot new software installations. This box builds a base Ubuntu 12.04 box with no packages installed. See the `src` directory for example compile scripts when adding new software.

```shell
# The development VM will not autostart
# It must be specified by name
vagrant up dev
# To SSH into the development box
vagrant ssh dev
```

**host**: <http://dreambox.dev>

## Build with Packer

Building with [Packer](https://www.packer.io/) may build a more accurate box, but takes quite a bit longer. If you don't already have Packer installed, you can [download it from packer.io](https://www.packer.io/downloads.html) or install it via [Homebrew](http://brew.sh/) by running `brew install packer`.

```shell
# From the dreambox project root
./build
```

The `build` script will build the box locally and add it to Vagrant so you can then test with an existing project.

```ruby
# Use the pre-release version in a project's Vagrantfile
config.vm.box = "dreambox_pre"
```

[getting_started]: Home
