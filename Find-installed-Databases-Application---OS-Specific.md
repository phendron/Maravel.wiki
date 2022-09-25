# Windows 11

## Powershell Command:

```bash
Get-ChildItem "HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall"
foreach($obj in $InstalledSoftware){write-host $obj.GetValue('DisplayName') -NoNewline; write-host " - " -NoNewline; write-host $obj.GetValue('DisplayVersion')}
```
The above powershell command queries the Current User Uninstall Registry as demonstrated by `HKCU` for (Current User).

## command Output:

```bash
{3E2EADC8-1B8E-4960-B21E-87519 AuthorizedCDFPrefix :
9962D53}                       Comments            :
                               Contact             :
                               DisplayVersion      : 8.0.30
                               HelpLink            :
                               HelpTelephone       :
                               InstallDate         : 20220924
                               InstallLocation     : C:\Program Files\MySQL\MySQL Server 8.0\
                               InstallSource       : C:\ProgramData\MySQL\MySQL Installer for Windows\Product Cache\
                               ModifyPath          : MsiExec.exe /I{3E2EADC8-1B8E-4960-B21E-875199962D53}
                               Publisher           : Oracle Corporation
                               Readme              :
                               Size                :
                               EstimatedSize       : 525758
                               UninstallString     : MsiExec.exe /I{3E2EADC8-1B8E-4960-B21E-875199962D53}
                               URLInfoAbout        :
                               URLUpdateInfo       :
                               VersionMajor        : 8
                               VersionMinor        : 0
                               WindowsInstaller    : 1
                               Version             : 134217758
                               Language            : 1033
                               DisplayName         : MySQL Server 8.0
```

Great so now we can get Install Application information on Windows 11, but we should clean this up a bit don't you think?

## Powershell installed Applications Command to Array

```bash
powershell "$list = @(); $InstalledSoftware = (Get-ChildItem \'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\'); foreach($obj in $InstalledSoftware){if($obj.getValue(\'DisplayName\') -And $obj.getValue(\'Publisher\') -And $obj.getValue(\'VersionMajor\')){$list+=(\'[\"\'+$obj.getValue(\'DisplayName\')+\'\"\',\',\"\'+$obj.getValue(\'Publisher\')+\'\"\',\',\"\'+$obj.getValue(\'VersionMajor\')+\'\"]\');};} write-host ($list);"
```
## Output

```bash
["Microsoft Visual C++ 2013 x64 Additional Runtime - 12.0.40664" ,"Microsoft Corporation" ,"12"] ["Microsoft Visual C++ 2010 x64 Redistributable - 10.0.40219" ,"Microsoft Corporation" ,"10"] ["Microsoft Visual C++ 2012 x64 Additional Runtime - 11.0.61030" ,"Microsoft Corporation" ,"11"] ["Microsoft Visual C++ 2022 X64 Additional Runtime - 14.32.31326" ,"Microsoft Corporation" ,"14"] ["MySQL Server 8.0" ,"Oracle Corporation" ,"8"] ["Microsoft Visual C++ 2013 x64 Minimum Runtime - 12.0.40664" ,"Microsoft Corporation" ,"12"] ["Microsoft Update Health Tools" ,"Microsoft Corporation" ,"4"] ["LibreOffice 7.4.0.3" ,"The Document Foundation" ,"7"] ["Microsoft Visual C++ 2022 X64 Minimum Runtime - 14.32.31326" ,"Microsoft Corporation" ,"14"] ["Microsoft Visual C++ 2012 x64 Minimum Runtime - 11.0.61030" ,"Microsoft Corporation" ,"11"]
```