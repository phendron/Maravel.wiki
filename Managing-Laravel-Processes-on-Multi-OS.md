## How to find the Laravel Application Process on specific OS

### Microsoft Windows - Process Retrieval

Microsoft windows provides various shell commands to retrieve process specific information such as `wmic`

Running the following command outputs a string containing all cmd.exe process & information such as (process ID, Parent Process ID, Executable Path, Name & Command Line).

**Command Input:**

`wmic process get processid,parentprocessid,executablepath,name,commandLine | find "cmd.exe"`

**Command Output:**

```bat
cmd /V:ON /E:ON /D /C (C:\Users\Admin\xampp\php\php.exe -S 127.0.0.1:8000 "C:\Users\Admin\xampp\htdocs\sites\Maravel\vendor\laravel\framework\src\Illuminate\Foundation\Console/../resources/server.php") 1>"C:\Users\Admin\AppData\Local\Temp\sf_proc_00.out" 2>"C:\Users\Admin\AppData\Local\Temp\sf_proc_00.err"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    C:\Windows\SYSTEM32\cmd.exe                                                                                                  cmd.exe                      8012             7984   
```

**How to Parse Command Output**

1. Split the strings by each new line

2. split the new array string by each space

3. Then remove white spaces from the new array, we end up with the following array format: 

**Result of Parsing Command Output**

```php
array(cmd, 
      /V:ON, 
      /E:ON, 
      /D, 
      /C, 
      (C:\Users\Admin\xampp\php\php.exe', 
      -S',
      '127.0.0.1:8000',
      "C:\Users\Admin\xampp\htdocs\sites\Maravel\vendor\laravel\framework\src\Illuminate\Foundation\Console/../resources/server.php"),
      1>"C:\Users\Admin\AppData\Local\Temp\sf_proc_00.out",
      2>"C:\Users\Admin\AppData\Local\Temp\sf_proc_00.err",
      C:\Windows\SYSTEM32\cmd.exe,
      cmd.exe,
      8012,
      7984);
```

**Finding & Validating Processes by Directory/Folder Name**

If `$array[0]=="cmd"` We have a valid cmd process that contains data we need to search to find our process infromation.

We then check `if(str_contains(base_path().DIRECTORY_SEPARATOR."..".DIRECTORY_SEPARATOR.$project_dir_name, $array[8])` where $project_dir_name is the name of the Folder e.g. "Maravel".
 
If this evaluates to true then we have found the process of the Laravel Application.

To get the Processs-ID we access the array backwards as follows `$PID=$array[-2];` & just like that we retreived the Laravel Application Process ID on Microsoft Windows.

**Note:** This may not be the most complete or elegant solution to finding the process & relevant information on a Microsoft Windows OS.

**Depreciated:** WMIC is depreciated this method will be replaced before the initial release.

# Upgrading Depreciated WMIC call

since wmic is depreciated we need to use a supported method, so we are going to go with the powershell equivalence function `Get-WmiObject`

```bash
C:\Users\Admin>powerhsell
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

Install the latest PowerShell for new features and improvements! https://aka.ms/PSWindows

PS C:\Users\Admin> Get-WmiObject Win32_Process -Filter "name = 'php.exe'" | Select-Object CommandLine

CommandLine
-----------
php  artisan serve
C:\Users\Admin\xampp\php\php.exe  -S 127.0.0.1:8000 "C:\Users\Admin\xampp\htdocs\sites\Maravel\vendor\laravel\framework\src\Illuminate\Foundation\Console/../resources/server.php"
```
### CommandLine Output
The output is deliminated newlines foreach `php.exe` process that is equivilant to our previous `wmic` array output array[6] - array[8];

***

## How to Terminate a process on specific OS

### Microsoft Windows - Process Termination

Microsoft Windows provides various functions to manage processes through shell command one such command is `taskkill`. To terminate a process the following command would normally be run:

```bat
taskkill /F /PID [PROCESS ID]
```

While the above command will terminate the process it will not terminate a Laravel Application since when Laravel Applications are Executed using the `php artisan serve` command. Artisan starts a PHP process through a shell using the command line, this PHP process then creates a child process.

So Terminating the Parent Process as did in the previous command does not actually terminate the process. To Terminate the Parent & Child Processes we have to run the following command:

```bat
taskkill /F /T /PID [PROCESS ID]
```

 Now we have succesfully terminated a Laravel Application Process on Microsoft Windows.

***
**Previous Page:** [How to boot a Laravel Application](https://github.com/phendron/Maravel/wiki/How-to-Boot-a-Laravel-Application) | **Next Page:** [Laravel Maintenance Mode](https://github.com/phendron/Maravel/wiki/Laravel-Maintenance-Mode)