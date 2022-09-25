Laravel's Logging service is powered by [Monolog](https://github.com/Seldaek/monolog) an opensource logging tool for PHP.

## Application Logs

Laravel Applications provides logs on instances located at `[Laravel Application directory]/storage/logs/`.

The main Laravel logs are stored at `[Laravael Application Directory]/storage/logs/laravel`.

### File Structure Example: 
`[Laravael Application Directory]/storage/logs/laravel`

```bat
[2022-09-14 15:29:42] local.ERROR: json_decode(): Argument #1 ($json) must be of type string, array given {"exception":"[object] (TypeError(code: 0): json_decode(): Argument #1 ($json) must be of type string, array given at C:\\Users\\Admin\\xampp\\htdocs\\sites\\example-project\\app\\Http\\Controllers\\LaravelManagerController.php:130)

[stacktrace]

#0 C:\\Users\\Admin\\xampp\\htdocs\\sites\\example-project\\app\\Http\\Controllers\\LaravelManagerController.php(130): json_decode(Array, true)

#1 C:\\Users\\Admin\\xampp\\htdocs\\sites\\example-project\\app\\Http\\Controllers\\LaravelManagerController.php(154): App\\Http\\Controllers\\LaravelManagerController->getRoutes('C:\\\\Users\\\\Admin...')
```

## Log Levels

Log levels are provided through Monolog & replicated based on the [Request For Comment (RFC 5424)](https://www.rfc-editor.org/rfc/rfc5424).

### Available Log Levels

*  emergency
*  alert
*  critical
*  error
*  warning
*  notice
*  info
*  debug


## Reading & Parsing Logs

Monolog seems to lack the ability to retrieve stored logs within PHP. Instead Reading & Parsing logs are handled by third party libraries in which Monolog actively advocates for on its wiki. Unless i am missing the part in the API where that's my problem, please by all means correct me. While that's all well & good, it isn't really. 

There are two critical things Monolog is missing. The first is the basic ability to retrieve & parse its own composed logs. While the second is the ability to parse custom logs without having to first understand the log structure & define PCRE / PCRE2 to handle them.


## What is the default structure of Monolog's Log Files?

`monolog/blob/main/src/Monolog/Formatter/LineFormatter.php`
```php
[Line]
[ 28 ] - public const SIMPLE_FORMAT = "[%datetime%] %channel%.%level_name%: %message% %context% %extra%\n";
```

**Valid Monolog Log PCRE:**
```php
/\[(?P<datetime>.*)\] (?P<channel>\w+).(?P<level_name>\w+): (?P<message>.*[^ ]+) (?P<context>[^ ]+) (?P<extra>[^ ]+)/
```

## Parsing Monolog Logs in native PHP

```php
private function getMonologLog(string $file = ""){

$pattern = '/\[(?P<date>.*)\] (?P<channel>\w+).(?P<level>\w+): (?P<message>.*[^ ]+) (?P<context>[^ ]+) (?P<extra>[^ ]+)/';

$splFile = new \SplFileObject($file, 'r');

$i = 0;

$logs = [];
$line = "";
while (!$splFile->eof()) {
    $line.=$splFile->current();
    $line.=$splFile->next();
    $i++;

if(!is_string($line) || strlen($line) === 0) {
	continue;
}

preg_match($pattern, $line, $data);

if (!isset($data['date'])) {
	continue;
}

$logs[] = array(
'date' => $data['date'],
'channel' => $data['channel'],
'level' => $data['level'],
'message' => $data['message'],
'context' => json_decode($data['context'], true),
'extra' => json_decode($data['extra'], true)
);
	
$line="";
}
return $logs;
}

```

The above function `getMonologLog(string $file = "")` takes the Monolog Log file path & returns an array containing the default Monolog Log Structure **(Date, Logger, Level, Message, context, Extra)**.

![6ucmv8](https://user-images.githubusercontent.com/89828158/191846513-838b976a-a1d6-44be-a487-9398733a9d4e.jpg)

***
**Previous Page:** [Networking, Ports, Artisan & PHP](https://github.com/phendron/Maravel/wiki/Network,-Ports,-Artisan-&-PHP) | **Next Page:** [Databases, Laravel & OS Specific Support](https://github.com/phendron/Maravel/wiki/Databases,-Laravel-&-OS-Specific-Support)