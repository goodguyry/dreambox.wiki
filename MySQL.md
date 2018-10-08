## Users

*Default Users*

| Username  | Password |
|:---------:|:--------:|
| `root`    | root     |
| `vagrant` | vagrant  |

The `vagrant` user is granted permissions on all databases created during provisioning.

## phpMyAdmin

Visit [dream.box/phpmyadmin/](http://dream.box/phpmyadmin/)

| Host        | Username  | Password  |
|:-----------:|:---------:|:---------:|
| `127.0.0.1` | `vagrant` | `vagrant` |

## Restart MySQL.

```shell
sudo /etc/init.d/mysql restart
```
