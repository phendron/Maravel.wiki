## Laravel Application Environment Configuration File

Laravel Applications have an environment configuration that is specific to the hosting / hardware requirements, Laravel advises that the `.env` file is published to any public repositories due to security concerns & hence each use case must instantiate its own environment file.

### Environment Configuration File Structure


```php
APP_NAME=Maravel
APP_ENV=local
APP_KEY=base64:0N0FW0xZTg51B4xTUcCPIqTZ4vS9SJXGIE70EQDPZvtL+gsmXCAKFzEEOAw=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=example_project
DB_USERNAME=root
DB_PASSWORD=

BROADCAST_DRIVER=log
CACHE_DRIVER=file
FILESYSTEM_DISK=local
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120
MEMCACHED_HOST=127.0.0.1

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_MAILER=smtp
MAIL_HOST=mailhog
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=
AWS_USE_PATH_STYLE_ENDPOINT=false

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME=https
PUSHER_APP_CLUSTER=mt1

VITE_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
VITE_PUSHER_HOST="${PUSHER_HOST}"
VITE_PUSHER_PORT="${PUSHER_PORT}"
VITE_PUSHER_SCHEME="${PUSHER_SCHEME}"
VITE_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```
### How do you work with Laravel Environment Configuration Files

Laravel provides PHP specifc classes / functions to retreive & update enviroment configuration settings.

### Yeah that's great but how can we work with environment configuration files outside a Laravel Applicaation Instance?

Since the Laravel Application Environment Configuration File structure is relatively basic working with it outside of the context of an initialized Laravel instance is simple. Just grepping the file & performing basic splitting & pairing to gather all the configuration settings as an acessable array.

```php
<?php

$environment_configuration_file_path=base_path().DIRECTORY_SEPARATOR."..".DIRECTORY_SEPARATOR.$project_directory_name.DIRECTORY_SEPARATOR.".env";

$environment_configuration_file_content=file_get_contents($environment_configuration_file_path);

$content_lines = explode("\n", $environment_configuration_file_content);

?>
```

***
**Previous Page:** [Caching in Laravel](https://github.com/phendron/Laravel/wiki/Caching-in-Laravel) | **Next Page:** [Networking, Ports, Artisan & PHP](https://github.com/phendron/Laravel/wiki/Network,-Ports,-Artisan-&-PHP)