## Getting Started with Dreambox

To use this box with an existing project, add the following to your Vagrantfile:

```ruby
config.vm.box = "goodguyry/dreambox"
```

**- or -** initialize a new project using this box by running the following command:

```shell
vagrant init goodguyry/dreambox
```

### Box Configuration

Dreambox is configured via a `vm-config.yml` file in the project root (the same directory as the `Vagrantfile`).

However, if you'd prefer to place the configuration file in a sub-directory, or give it a different name, declare a `config_file` variable at the top of the `Vagrantfile` (outside of the Vagrant config block) and give it the path to your config file.

```ruby
# Default: vm-config.yml
config_file = 'vm-config.yml-example'

Vagrant.configure(2) do |config|
...
end
```

#### Global settings

`name`  
Default: `'dreambox'`  
> The box name, used for the SSL certificate and key names.

```yaml
name: 'dreambox'
```

`php`  
Default: `'70'`  
Options: `56`, `70`, `71`  
> The version of PHP to be used for all sites; can be overridden by a site's `php` value.

```yaml
php: '56' # can be a string or integer
```

`ssl`  
Default: `false`   
> Enable/disable SSL for all sites; can be overridden by a site's `ssl` value.

```yaml
ssl: false
```

#### Site settings

Site configuration is held in a YAML dictionary, each representing one site to be created. The root of each dictionary is the site name.

```yaml
sites:
  'dreambox':
    host: 'www.dreambox.test' # required
    root: 'dreambox.com' # required
    sync: 'web/' # required
    user: 'db_user' # required
    group: 'db_group'
    public: 'public_html'
    aliases:
      - 'dreambox.test'
    subdomains:
      app: 'app/'
      help: 'app/help/'
    ssl: true
```

**Required**

`host`  
> The main hostname for the site; used as the virutal host's `ServerName`. If SSL is enabled, this will also be added to the SSL certificate. 

```yaml
host: 'www.dreambox.test'
```

`root`  
> The site's root directory, generally the site's full domain. Used as the `destination` parameter for the [Vagrant synced folder][synced_folder].

```yaml
root: 'dreambox.com'
```

`sync`  
> The local path to the site files, relative to the project root. Used at the `source` parameter for the [Vagrant synced folder][synced_folder]. Trailing slash is not required.

```yaml
sync: 'web/'
```

`user`  
> The site's DreamHost username.

```yaml
user: 'db_user'
```

**Optional**

`php`  
Default: `'70'`  
Options: `56`, `70`, `71`  
> The version of PHP to be used for this site; this will override any globally set value.

```yaml
php: '56'
```

`ssl`  
> A boolean value for whether or not to enable SSL for this site. This value will override any globally set value.

```yaml
ssl: true
```

`aliases`  
> A list of values used as the virtual host's `ServerAlias`. If SSL is enabled, these will also be added to the SSL certificate.

```yaml
aliases:
  - 'dreambox.test'
  - '*.dreambox.test'

# - or -

aliases: [ 'dreambox.test', '*.dreambox.test' ]
```

`public`  
> The name of the directory from which the site's files will be served, if different from `root`.

```yaml
public: 'public_html'
```

`subdomains`  
> A dictionary of `key:value` pairs describing the subdomains to create for the site, with the `key` being the subdomain name and the `value` being the directory path relative to `root`. If SSL is enabled, subdomains will be added to the SSL certificate. Trailing slash is not required.

```yaml
subdomains:
  app: 'app/'
  help: 'app/help/'

# - or -

subdomains: { app: 'app/', help: 'app/help/' }
```

`group`  
Default: `'dreambox'`  
> The group to which `user` belongs.

```yaml
group: 'db_group'
```

### Example `vm-config.yaml`

```yaml
name: 'dreambox'
php: '7'
ssl: true

sites:
  'dreambox':
    host: 'www.dreambox.test'
    root: 'dreambox.com'
    sync: 'web/'
    user: 'db_user'
    group: 'my_group'
    public: 'public_html'
    aliases:
      - 'dreambox.test'
    subdomains:
      app: 'app/'
      help: 'app/help/'
```

See the [test configurations](../blob/0.3.0-base/tests/configs/) for more examples.

[synced_folder]: https://www.vagrantup.com/docs/synced-folders/basic_usage.html
