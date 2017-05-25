**BREAKING CHANGES on 0.2.x: See [Upgrading-Dreambox](Upgrading-Dreambox)**

## 0.2.3

- Fixes invalid MySQL socket path ([#25](../issues/25)) ([@meowsus](../../../meowsus))
- Adds Git ([@jbtule](../../../jbtule))
- Adds Ruby 1.8 ([@jbtule](../../../jbtule))
- Adds public folder setting ([@jbtule](../../../jbtule))
- Reverts `useradd` removal ([@jbtule](../../../jbtule))
  - Sets correct sync folder permissions
  - Adds user to `sudoers`
  - Allows for logging in with new provisioned user

## 0.2.2

- Updates MySQL to use readline
- Updates PHP to 5.6.29
- Updates Apache to 2.2.31
- Sets `test` as primary development VM and prevents `dev` autostart
- Removes `userdel` from `user_setup`
- Updates motd with Wiki links
- Adds initial SSL support

## 0.2.1

- Adds missing Vagrantfile template
- Moves documentation to [the Wiki](Home)

## 0.2.0

- Removes ModSecurity
- Fixed MySql autostart ([#9](../issues/9)) ([@NReilingh](../../../NReilingh))
- `user_setup` no longer creates a user
- The main sync folder for the web root is now created automatically
- Adds example Vagrantfile
- `user_setup` is now automatically run during `vagrant up`
- Adds packaged Vagrantfile to simplify the setup process
- Fixes a build error when `dropbox_pre` isn't found

## 0.1.1

- Added a Dreambox Message of the Day (motd)
- Fixed an issue preventing sites from displaying when accessed via IP address
- Added compiled package files
- Cleaned up documentation (more to come...)
- Disabled Sendfile [mitchellh/vagrant#351 (comment)](https://github.com/mitchellh/vagrant/issues/351#issuecomment-1339640)
- Fixed broken MySQL build script
- Restructured source files and development workflow
- Fixed PROJECT_ROOT variable used by `user_setup`
- Updated broken package source URLs
- Enabled and loaded shared Apache modules

## 0.1.0

Initial release
