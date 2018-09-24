## Getting Started with Dreambox

**If you'd like to help test Dreambox 0.3.0-beta, please see [the 0.3.0 configuration notes](../wiki/0.3.0). The following information is for version =< 0.2.x**

I recommend starting with [the example Vagrantfile][example] and going from there. 

```shell
# Run this from your project root
curl https://raw.githubusercontent.com/goodguyry/dreambox/master/Vagrantfile-example > Vagrantfile
```

Dreambox is meant to replicate DreamHost's shared hosting environment. In order to ensure your local setup matches that of your hosting environment, update the `$user_vars` values in [the example Vagrantfile][example] to match your Dreamhost setup.

A user setup script is _automatically run_ by Dreambox during `vagrant up`. The following Hash **must** be in your Vagrantfile for Dreambox to provision correctly:

```ruby
# Environment variables for automating user_setup
$user_vars = {
  'DREAMBOX_USER_NAME' => 'my-user',      # DreamHost username
  'DREAMBOX_SITE_ROOT' => 'example.com',  # Site root directory
  'DREAMBOX_PROJECT_DIR' => 'web' ,       # Relative to project root
  "ENABLE_SSL" => true                    # Defaults to false
  'DREAMBOX_SITE_NAME' => 'example.dev',  # Use local site's TLD
  'DREAMBOX_PUBLIC_SITE_ROOT' => 'public' # Optional path to public folder
}
```

In the above example, the web root would be at `/home/my-user/example.com`.

### Other Usage Options

To use this box with an existing project, add the following to your Vagrantfile:

```ruby
config.vm.box = "goodguyry/dreambox"
```

**- or -** initialize a new project using this box by running the following command:

```shell
vagrant init goodguyry/dreambox
```

With either of these last two options, take care to set up your Vagrantfile like [the example][example] provided.

## MySQL Setup (Optional)

To set a password for the root mysql user, run `mysql_secure_installation` from within the VM.

```shell
vagrant up
vagrant ssh
mysql_secure_installation
```

[example]: ../blob/master/Vagrantfile-example
