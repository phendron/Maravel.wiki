**Overview:** Within This Chapter we will explore Issues & Problems that arise during the development of the Maravel Laravel Application & the Solutions to Mitigate them.

## File Information Cacheing Issue (Inode, cacheing, PHP & Artisan)

During development of the Cache Update feature that verifies if the current caches in a Laravel Application reflect the current state of the application. A Problem was encountered where PHP's `fileatime() filectime() && filemtime()` functions would return an incorrect timestamp for all files queried.

### Verifying the root cause of the Issue

While running the following command from the Maravel application using PHP's `exec()` function highlights the issue:

`exec("php -r print($route_cache_file.' - '.fileatime($route_cache_file_path));")`

#### Command Output

`(C:\\Users\\Admin\\xampp\\htdocs\\sites\\Maravel\\routes\\api.php) - 1662099054`

`(C:\\Users\\Admin\\xampp\\htdocs\\sites\\Maravel\\routes\\channels.php) - 1662099054`

`(C:\\Users\\Admin\\xampp\\htdocs\\sites\\Maravel\\routes\\console.php) - 1662099054`

`(C:\\Users\\Admin\\xampp\\htdocs\\sites\\Maravel\\routes\\web.php) - 1662099054`

The previous command outputs lines of `[route-file-path] - [timestamp]` when executed in a foreach loop reporting the same timestamp `[timestamp] == 1662099054` for all files.

#### Running the same command from the CLI in Windows

While if we run the same command from the CLI in Windows outside of our Maravel Instance the output provides the correct information for each file

`php -r "$routes=['api.php','channels.php','console.php','web.php']; foreach($routes as $route){print('./routes/'.$route.' - '.stat('./routes/'.$route)['mtime'].PHP_EOL);}"`

#### CLI Command Output

`./routes/api.php - 1663518776`

`./routes/channels.php - 1663518776`

`./routes/console.php - 1663518776`

`./routes/web.php - 1663579248`

#### So why is this happening & how can it be fixed?

One would think we have encountered a caching issue within PHP in relation to the Stat / iNode interface, right? Well upon further investigation it doesn't appear to be a normal caching issue if it is one. Lets pretend it is an issue with PHP's iNode / Stat Cache interface we should be able to clear that with the `clearstatcache(bool $clear_full_path=false, string $file = null)` function? So lets tell the function to clear the cache for each specific file as follows:

`$routes=['api.php','channels.php','console.php','web.php'];`

`foreach($routes as $route){`

`clearstatcache(true, './routes/'.$route);`

`echo './routes/'.$route.' - '.filemtime('./routes/'".$route.");`

`}`

#### Command Output

`./routes/api.php - 1663518776`

`./routes/channels.php - 1663518776`

`./routes/console.php - 1663518776`

`./routes/web.php - 1663518776`

Much Wow, so that didn't work... The question is why in the null pointer didn't the `clearstatcache()` function fix the issue?
Maybe our issue is not a caching one? If it's not a caching issue then what in the world of [Row-Hammer-Attacks] is the Issue?

![6twr2o](https://user-images.githubusercontent.com/89828158/191015792-38049a48-75c1-4e65-be2d-b81ccff81cdf.gif)


Before I got to figure out the problem this happened....

![6twx69](https://user-images.githubusercontent.com/89828158/191025136-50fff58d-6c6d-4827-9eb3-0d7cd7d9969d.jpg)

& Now i need to reproduce the problem to replicate the problem...To solve the issue.

### So what have we tried that failed?

Below is a list of function calls & methods that were tried & failed.

* `File::lastModified(string $file)` Laravel's native function call to get the time a file was last modified is just a wrapper function of PHP's native function call `filemtime(string $file)`. - **[FAILED]**

* `filemtime(string $file);` - **[FAILED]**

* `clearstatcache(); filemtime(string $file);` - **[FAILED]**

* `clearstatcache(true, string $file); filemtime(string $file);` - **[FAILED]**

* `stat(string $file)['mtime'];` - **[FAILED]**

* `clearstatcache(); stat(string $file)['mtime'];` - **[FAILED]**

* `clearstatcache(true, string $file); stat(string $file)['mtime'];` - **[FAILED]**

