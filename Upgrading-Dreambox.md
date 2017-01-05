## Upgrading from v0.1.x to v0.2.x

### Vagrantfile changes

There are several breaking changes in the Vagrantfile requirements for Dreambox v0.2.x.

- `$user_vars` must now be set _outside_ of the `Vagrant.configure` object
- Dreambox will automatically set the main sync folder for you
- Dreambox will automatically run `user_setup` for you, so remove its provision statement from your Vagrantfile

See the [example Vagrantfile](../blob/master/Vagrantfile-example) for more.