# Dreambox

## Getting Started

Initialize a new project using this box by running the following commands:

```shell
vagrant init goodguyry/dreambox
vagrant up
```

To use this box with an existing project, use the following in your Vagrantfile:

```ruby
config.vm.box = "goodguyry/dreambox"
config.vm.box_url = "https://atlas.hashicorp.com/goodguyry/boxes/dreambox"
```