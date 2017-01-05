# Dreambox

## Getting Started

**To use the example Vagrantfile as a starting point**, pull [the example Vagrantfile](../blob/master/Vagrantfile-example) into your project directory:

```shell
curl https://raw.githubusercontent.com/goodguyry/dreambox/master/Vagrantfile-example > Vagrantfile
```

**To add Dreambox to an existing project**, add the following to your project's Vagrantfile:

```ruby
config.vm.box = "goodguyry/dreambox"
```

**Or, start from scratch** by initializing a new project using this box:

```shell
vagrant init goodguyry/dreambox
```