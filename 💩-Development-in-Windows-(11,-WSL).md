# Troubles

## Connection to port 3000 doesn't work

It looks like `winnat` automatically excludes 100 new ports at every new WSL start. When port 3000 is in this range, it becomes unavailable from WSL.

### Show excluded ports

```cmd
netsh interface ipv4 show excludedportrange protocol=tcp
```

### Show dynamic ports range

```cmd
netsh int ipv4 show dynamicportrange proto=tcp
```

### Delete excluded port range

```cmd
netsh int ip delete excludedportrange proto=tcp startport=2961 numberofports=100
```

This command requires `winnat` service to be stopped. And just `winnat` service restart can help without manual port range removal.

```cmd
net stop winnat
```

### Change dynamic port range

It can potentially prevent blocking port 3000 (haven't tested):

```cmd
netsh int ipv4 set dynamicportrange proto=tcp startport=10000 numberofports=3000
```

### Context

* [reddit.com/any_thoughts_why_port_3000_is_not_forwarding_but](https://www.reddit.com/r/bashonubuntuonwindows/comments/ouhb95/any_thoughts_why_port_3000_is_not_forwarding_but/)
* [superuser.com/many-excludedportranges-how-to-delete-hyper-v-is-disabled](https://superuser.com/questions/1579346/many-excludedportranges-how-to-delete-hyper-v-is-disabled)
