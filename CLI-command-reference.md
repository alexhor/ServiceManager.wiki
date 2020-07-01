# All commands from the command line interface

## Domain commands

Select an existing or create a new top level domain
```
[select|create] [dm|domain] [DOMAIN]
```

Leave the currently selected domain
```
[exit] [dm|domain]
```

Delete the currently selected domain
```
[delete] [dm|domain]
```

Get all available domains
```
[get|list|ls|current] [dm|domain]
```


## SubDomain commands

**A top level domain has to be selected first for any subdomain command to work**

Select an existing or create a new subdomain within the currently selected top level domain
```
[select|create] [sd|subdomain] [SUBDOMAIN]
```

Leave the currently selected subdomain
```
[exit] [sd|subdomain]
```

Delete the currently selected domain
```
[delete] [sd|subdomain]
```

Get all available domains
```
[get|list|ls|current] [sd|subdomain]
```


## Module commands

**A subdomain has to be selected first for amy module command to work**

Currently available module names: (more will follow soon)
  * WordPress
  * Nextcloud
  * Zammad

Create a new module for the current subdomain
(This replaces any currently active modules)
```
[add|create] [md|module] [MODULE]
```

Delete any active module for the current subdomain. (This shuts down all running containers and deletes all local files)
```
[delete|rm|clean] [md|module]
```


Bring the active module for the current subdomain up
```
[up] [md|module]
```

Shut the active module for the current subdomain down. (This only shuts down the containers and leaves all local files untouched)
```
[down] [md|module]
```

Get the active module for the current subdomain
```
[get|list|ls|current] [md|module]
```