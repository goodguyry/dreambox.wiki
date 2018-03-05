## Upgrading to `0.3.x`

See the [0.3.0 documentation](0.3.0.md) for information about upgrading to 0.3.x

## Upgrading from `0.1.x` to `0.2.x`

### Vagrantfile changes

There are several breaking changes in the Vagrantfile requirements for Dreambox `0.2.x`.

- `$user_vars` must now be set _outside_ of the `Vagrant.configure` object
- Dreambox will automatically set the main sync folder for you
- Dreambox will automatically run `user_setup` for you; remove its provision statement from your `v0.2.x` Vagrantfile

See the [example Vagrantfile][example] for more.

[example]: ../blob/master/Vagrantfile-example
