## 0.3.0-beta-1

**BREAKING CHANGES in 0.3.x: See [Upgrading-Dreambox](Upgrading-Dreambox)**

### New:

- GENERAL: Uses Dreamhost NDN repositories.
	- Prefixed with `ndn-` in `dpkg -l`
- GENERAL: Adds ability to create multiple vhosts during vagrant up (#5).
- PHP: Adds the ability to choose between multiple PHP versions.
- PHP: Adds the ability to run different PHP versions on each site.
- CONFIGURATION: Moves configuration to external YAML file.
- CONFIGURATION: Adds subdomain support.
- CONFIGURATION: Adds support for public root.
- CONFIGURATION: Adds support for aliases.

### Updated:

- GENERAL: Updates Ubuntu to 14.04.5
- GENERAL: Updates MySQL to `5.6.33`
- PHP: Updates PHP to versions `5.6.33`, `7.0.27`, and `7.1.13`
- SSL: Sets up a Certificate Authority (no more self-signed certificates).
- SSL: Uses subjectAltName for all hosts.
	- [commonName matching is deprecated](https://groups.google.com/a/chromium.org/forum/m/#!topic/security-dev/IGT2fLJrAeo)

### Fixed:

- GENERAL: Corrects user home directory permissions.

### Deprecated:

- SSH: No longer SSH into VM with specific user.

**BREAKING CHANGES in 0.2.x: See [Upgrading-Dreambox](Upgrading-Dreambox)**

## 0.2.4


- Fixes an SSL bug ([#37](../issues/37))

## 0.2.4

- FIXED: SSL no longer automatically enabled ([#37](../issues/37))

## 0.2.3

- ADDED: Git ([@jbtule](../../../jbtule))
- ADDED: Ruby 1.8 ([@jbtule](../../../jbtule))
- ADDED: Public folder setting ([@jbtule](../../../jbtule))
- ADDED: Passwordless `sudo` for all users
- ADDED: Log in with provisioned user
- CHANGED: Reverts `useradd` removal ([@jbtule](../../../jbtule))
- FIXED: Invalid MySQL socket path ([#25](../issues/25)) ([@meowsus](../../../meowsus))
- FIXED: Sets correct sync folder permissions

## 0.2.2

- ADDED: Initial SSL support
- CHANGED: Updates MySQL to use readline
- CHANGED: Updates PHP to `5.6.29`
- CHANGED: Updates Apache to `2.2.31`
- CHANGED: Sets `test` as primary development VM and prevents `dev` autostart
- CHANGED: Updates motd with Wiki links
- REMOVED: Removes `userdel` from `user_setup`

## 0.2.1

- CHANGED: Moves documentation to [the Wiki](Home)
- FIXED: Adds missing Vagrantfile template

## 0.2.0

- ADDED: Example Vagrantfile
- ADDED: Packaged Vagrantfile to simplify the setup process
- CHANGED: The main sync folder for the web root is now created automatically
- CHANGED: `user_setup` is now automatically run during `vagrant up`
- FIXED: Fixed MySQL autostart ([#9](../issues/9)) ([@NReilingh](../../../NReilingh))
- FIXED: Build error when `dropbox_pre` isn't found
- REMOVED: Removes ModSecurity
- REMOVED: `user_setup` no longer creates a user

## 0.1.1

- ADDED: Dreambox Message of the Day (motd)
- ADDED: Compiled package files
- CHANGED: Cleaned up documentation (more to come...)
- CHANGED: Disabled Sendfile [mitchellh/vagrant#351 (comment)](https://github.com/mitchellh/vagrant/issues/351#issuecomment-1339640)
- CHANGED: Restructured source files and development workflow
- CHANGED: Enabled and loaded shared Apache modules
- FIXED: An issue preventing sites from displaying when accessed via IP address
- FIXED: Broken MySQL build script
- FIXED: PROJECT_ROOT variable used by `user_setup`
- FIXED: Broken package source URLs

## 0.1.0

Initial release
