## What are the Caches that exist for a Laravel Application?

Within a Laravel Application files are cached when an action is trigger that links to a specific cache for example (Environment Configuration, Routes, Views & Events). Each cache can be enabled application wide where (All relevant files sent to the cache) or disabled system wide where (All relevant Files erased from the cache).

Laravel provides the following Caches that are Initialized through Artisan or pragmatically within an Application:

### Config Cache

`php artisan config:cache`

### Route Cache

`php artisan route:cache`

### View Cache

`php artisan view:cache`

### Event Cache

`php artisan event:cache`


### How do we Know if Caches are enabled or disabled in a Laravel Application?

Upon enabling any of the above caches, various files in specific directories within the application are created. That allow cache status identification depending on if the file or files are present within the specified directory. The following outlines the caches, their specific directories & files.

#### Route Cache

**Route Cache File Path:** [Laravel Application Directory]/bootstrap/cache/routes-v7.php

#### View Cache

**View Cache File Path:** [Laravel Application Directory]/storage/framework/views/

**Note: Several files are created in the view cache file path if the view cache is enabled, if the cache is disabled then the view cache file path should only contain one file usually `.gitignore`.**

#### Event Cache

**Event Cache File Path:** [Laravel Application Directory]/bootstrap/cache/events.php

#### config Cache

**Config Cache File Path:** [Laravel Application Directory]/bootstrap/cache/config.php

***
**Previous Page:** [Laravel Maintenance Mode](https://github.com/phendron/Maravel/wiki/Laravel-Maintenance-Mode) | **Next Page:** [Environment Configuration In Laravel](https://github.com/phendron/Maravel/wiki/Environment-Configuration-In-Laravel)