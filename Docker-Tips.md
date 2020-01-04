
# Use non-root id
* get `<user_name>`, `<uid>` from `id -u`, `<gid>` from `id -g`
* access as root: `docker exec -it <container> /bin/bash`
```
groupadd -g <gid> <user_name>
useradd -r -u <uid> -g <user_name> <user_name>
passwd <user_name>
usermod -aG sudo,adm <user_name>
```
* access as user_name: `docker exec -it --user $(id -u):$(id -g)`
```

```