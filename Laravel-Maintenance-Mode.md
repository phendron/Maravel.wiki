## Laravel Application Maintenance Mode

Laravel Applications can be places in maintenance mode to restrict access to the application / services while updates are being perform.
Artisan provides a command line call method for placing applications into this mode as follows:

### Enabling Maintenance Mode

```bat
php artisan maintenance down
```

After being placed in the mode access to the instance through `127.0.0.1:8000` will return `Error 503 - [Service Unavailable]`.

### Disabling Maintenance Mode

To disable maintenance mode we perform the same command as befor except we chance the parameter `down` to `up` as follows:

```bat
php artisan maintenance up
```

### How do we determine if an application is in maintenance mode?

To determine if an application has been place in the `down || up` state Artisan creates the following file within the Laravel Application.

**Maintenance Mode File Path:** `[Laraval Application Directory]/storage/framework/down

**File Exists:** The Application is currently in maintenance mode
**File Doesn't Exist:** The Application is not currently in maintenance mode

***
**Previous Page:** [Managing Laravel Processes on Multi-OS](https://github.com/phendron/Laravel/wiki/Managing-Laravel-Processes-on-Multi-OS) | **Next Page:** [Caching in Laravel](https://github.com/phendron/Laravel/wiki/Caching-in-Laravel)