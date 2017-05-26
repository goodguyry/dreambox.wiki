## Getting Started with Dreambox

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

#### Box Config

`name`  
Default: `'dreambox'`  
> The box name, used for the SSL certificate name, as well as the VM name.

```yaml
name: 'dreambox'
```

`php`  
Default: `'5'`  
Options: `5`, `7`  
> The version of PHP to be installed. Only one value may be set per box.

```yaml
php: '5'
```

`ssl`  
Default: `false`   
> Enable/disble SSL for all sites; can be overridden by a site's `ssl` value.

```yaml
ssl: false
```

`host`  
> The main hostname. Useful for having each site be a subdomain off the same domain.

```yaml
host: dreambox.dev
```

#### Sites

Dictionaries, each representing one site to be created. The root of each dictionary is the site name.

```yaml
sites:
  'dreambox':
    username: 'db_user'
    root: 'dreambox.com'
    public: 'html'
    local_root: 'web/'
    host: 'www.dreambox.test'
    aliases:
      - 'dreambox.test'
      - '*.dreambox.test'
    subdomains:
      app: 'app/'
      help: 'app/help/'
    ssl: true
```

**Required**

`username`  
> The site's DreamHost username.

```yaml
username: 'db_user'
```

`root`  
> The site's root directory.

```yaml
root: 'dreambox.com'
```

`local_root`  
> The path to the local directory holding the site files, relative to project root. A trailing slash is not required.

```yaml
local_root: 'web/'
```

`host`  
> The main hostname for the site, used in SSL config as well as the Apache config `ServerName`.

```yaml
host: 'www.dreambox.test'
```

**Optional**

`aliases`  
> A list of values used in the Apache config `ServerAlias`.

```yaml
aliases:
  - 'dreambox.test'
  - '*.dreambox.test'

# - or -

aliases: [ 'dreambox.test', '*.dreambox.test' ]
```

`public`  
> The name of the directory from which the sites files will be served, if different from `root`.

```yaml
public: 'html'
```

`subdomains`  
> A dictionary of `key: value` pairs describing the subdomains to create for the site, with the `key` being the subdomain name and the `value` being the directory path relative to the `root`. A trailing slash is not required.

```yaml
subdomains:
  app: 'app/'
  help: 'app/help/'

# - or -

subdomains: { app: 'app/', help: 'app/help/' }
```

`ssl`  
> A boolean value for whether or not to enable SSL for this site. This value will override the globally set value.

```yaml
ssl: true
```

#### Example `vm-config.yaml`

```yaml
# vm-config.yaml
name: 'dreambox'
php: '7'
ssl: true

sites:
  'dreambox':
    username: 'db_user'
    root: 'dreambox.com'
    public: 'html'
    local_root: 'web/'
    host: 'www.dreambox.test'
    aliases:
      - 'dreambox.test'
      - '*.dreambox.test'
    subdomains:
      app: 'app/'
      help: 'app/help/'
    ssl: true
```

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
