While we have discussed previously some of the drawbacks with using Monolog & its lack of log retrieval functionality. We encounter logic based issues when dealing with grepping logs in Live Monitor Mode with the Maravel Application.

We need to develop a function that gets all new log updates & disregards ones we have previously got. Now there are multiple ways to accomplish this, the fastest way is to parse all logs into an array and keep a count up to the current log we have retrieved & throw everything else away before the log count number while returning everything else.

```PHP

private function getMonologLive(string $file = null, int $error_no){

$logs = $this->getMonologLogs($file);

$logs = array_splice($logs, 0, $error_no);

$return $logs;
}

```

The above function is very basic we just pass the `$file` indicating the log & the `$error_no` indicating the current error count we have retreive up to within the file.

## Issue that arise from using the afformentioned function

On major issue encountered using this function is the issue of log rotation when logs are rotated every nth Hour (Default 24 Hours) the log `$file` is cleared & to an archive. So when we attemp to use the `getMonologLive()` function `array_splice()` will return an empty `array()` until the grows to become greater than the current `$error_no`.

## so how do we deal with log rotation?

To deal with the issue of log rotation or invalid `$error_no` where `$error_no >= $log_size || $error_no <= 0` we simply wrap the `array_splice()` function with that conditional logic `if($log_size > $error_no && $error_no > 0){$logs=array_splice($logs, 0, $error_no);} else {$logs=array();}`.

### The complete `getMonologLive()` function

```PHP

private function getMonologLive(string $file = null, int $error_no){

$logs = $this->getMonologLogs($file);
$log_size = count($logs);

if($log_size > $error_no && $error_no > 0){
$logs = array_splice($logs, 0, $error_no);
} else {
$logs = array();
}

$return $logs;
}

```
This method is general the fastest approach to use, we can create different methods where using the date/time of each log error as the `$error_no` & instead of comparing the log error count we compare the date/time of each error log & only retrieve the logs that are greater that the current date/time. While a date/time log parsing function would be slower by some order of magnitude that one discussed here.