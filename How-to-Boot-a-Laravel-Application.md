## How to Boot a Laravel Application

To boot an application artisan provides a command line process call as follows:

`php artisan server`

This will boot the application on the default HOST provided within `.env` file.

### How to boot a Laravel Application on a specific port

To boot an application on a specific port we use the same command line call as before except we pass an additional parameter `--port [PORT NUMBER]` as follows:

`php artisan serve --port 443`


***

### How to boot a Laravel Application in PHP on specific OS

#### Microsoft Windows - Application Boot Process

### Issues with booting Processes in PHP

To boot an application within PHP on Microsoft Windows we run into a couple of issues. The first being that if we use either of the defined php system call functions `exec() || shell_exec()` the system will hang due to the fact the `php artisan serve` command does not exit until process termination.

The second issue we encounter is that the PHP process that calls the function will hang once again due to the child process needing the parent process to continue running to maintain its running state.

The third issue is that starting an application may not happen instantly & may force the parent process to once again hang.

### Mitigating Booting issues in PHP

To mitigate these issues we have to run the command `php artisan serve` as a background process we can achieve this with the `start /B` command in windows this allows our instance to run independent of the parent process. 

Second we have to pipe the output of the command to either `NUL` as defined in windows or to `C:\temp\[Laravel Application Name]\instance.log` so the parent process is free to detach from child process. 

Lastly we have to force close the calling process that executes the process to allow parent process to free itself from child process.

**The mitigated PHP function call stack to boot an application is as follows:**

```php
pclose(popen('start /B '.PHP_BINARY.' '.getcwd().DIRECTORY_SEPARATOR.'artisan serve --port '.$port.' > NUL','r'));
```

1. use the `popen([command], 'r')` to run our command
2. Use the `start /B` at the begining of the command to initiate a background process instance
3. call the php executable using the `PHP_BINARY` executable path constant definition.
4. pass the project specific artisan php executable script path with the `PHP_BINARY` executable path + adiitonal artisan parameters.
5. Then pipe the output to `> NULL`
6. Lastly we wrap everything with the `pclose()` to terminate the process shell execution

And that's how to execute a an instance of a Laravel Application on Microsoft Windows with any Issues.

***

**Previous Page:** [Maravel Development Wiki](https://github.com/phendron/Laravel/wiki/Maravel---Development-Wiki) | **Next Page:** [Managing Laravel Processes on Multi-OS](https://github.com/phendron/Laravel/wiki/Managing-Laravel-Processes-on-Multi-OS)