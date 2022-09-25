**Laravel provides first-party support for the following list of five databases:**

* MariaDB 10.3+ ([Version Policy](https://mariadb.org/about/#maintenance-policy))
* MySQL 5.7+ ([Version Policy](https://en.wikipedia.org/wiki/MySQL#Release_history))
* PostgreSQL 10.0+ ([Version Policy](https://www.postgresql.org/support/versioning/))
* SQLite 3.8.8+
* SQL Server 2017+ ([Version Policy](https://docs.microsoft.com/en-us/lifecycle/products/?products=sql-server))

_By default all Laravel Applications run a version of SQLite Currently version 3.8.8+._

**SQLite supports all Major & Non-Major Operating Systems as follows:**

* Linux
* Microsoft Windows
* Mac OS
* BSD

**PostgreSQL is supported by default on the following Operating Systems:**

* Ubuntu
* Debian
* RedHat
* SUSE

**PostgreSQL Can be installed on the following Operating systems:**

* Microsoft Windows **[**[Download Link](https://www.enterprisedb.com/postgresql-tutorial-resources-training?uuid=db55e32d-e9f0-4d7c-9aef-b17d01210704)**]**
* Mac OS X **[**[Download Link](https://www.enterprisedb.com/postgresql-tutorial-resources-training?uuid=f027c016-7c5b-43fd-beb7-59ee43135607)**]**

**MySQL can be installed on the following Operating Systems:**

* Microsoft Windows - **[**[Download Link](https://dev.mysql.com/downloads/file/?id=512697)**]**
* Mac OS - **[**[Download Link](https://dev.mysql.com/downloads/file/?id=512619)**]**
* Ubuntu Linux 22.04 (x86, 64-Bit) - **[**[Download Link](https://dev.mysql.com/downloads/file/?id=512284)**]**
* Debian Linux 11 (x86, 64-Bit) - **[**[Download Link](https://dev.mysql.com/downloads/file/?id=512372)**]**
* SUSE Linux Enterprise Server 15 (x86, 64-Bit) - **[**[Download Link](https://dev.mysql.com/downloads/file/?id=512416)**]**
* Red Hat Enterprise Linux 9 (x86, 64-Bit) - **[**[Download Link](https://dev.mysql.com/downloads/file/?id=512536)**]**


**MariaDB Can be installed on the following Operating Systems:**

* Microsoft Windows (x86, 64-Bit) - **[**[Download Link - Mirror Netherlands](https://mirrors.xtom.nl/mariadb/mariadb-10.9.3/winx64-packages/mariadb-10.9.3-winx64.msi)**]**
* Linux (x86, 64-Bit) - **[**[Download Link - Mirror Netherlands](https://mirrors.xtom.nl/mariadb/mariadb-10.9.3/bintar-linux-systemd-x86_64/mariadb-10.9.3-linux-systemd-x86_64.tar.gz)**]**


_**MariaDB Foundation provides packages for MariaDB versions newer than the version provided by the distribution only.**_

[MariaDB Repositories:](https://mariadb.org/download/?t=repo-config)


Microsoft SQL Server can be installed on the following Operating Systems:

* Microsoft Windows - **[**[Download Link](https://go.microsoft.com/fwlink/?linkid=2199011)**]**
* Alpine - **[**[Server Download Link](https://download.microsoft.com/download/b/9/f/b9f3cce4-3925-46d4-9f46-da08869c6486/msodbcsql18_18.1.1.1-1_amd64.apk) **|** [Tools Download Link](https://download.microsoft.com/download/b/9/f/b9f3cce4-3925-46d4-9f46-da08869c6486/mssql-tools18_18.1.1.1-1_amd64.apk)**]**
* Debian - **[**[v9 Download Link](https://packages.microsoft.com/config/debian/9/prod.list) **|** [v10 Download Link](https://packages.microsoft.com/config/debian/10/prod.list) **|** [v11 Download Link](https://packages.microsoft.com/config/debian/9/prod.list)**]**
* Red Hat / Oracle - **[**[v7 Download Link](https://packages.microsoft.com/config/rhel/7/prod.repo) **|** [v8 download Link](https://packages.microsoft.com/config/rhel/7/prod.repo)**]**
* SUSE - **[**[v11 Download Link](https://packages.microsoft.com/config/sles/11/prod.repo) **|** [v12 Download Link](https://packages.microsoft.com/config/sles/12/prod.repo) **|** [v15 Download Link](https://packages.microsoft.com/config/sles/15/prod.repo)**]**
* Ubuntu - **[**[v22.04 Download Link](https://packages.microsoft.com/config/ubuntu/22.04/prod.list) **|** [v20.04 Download Link](https://packages.microsoft.com/config/ubuntu/20.04/prod.list) **|** [v18.04 Download Link](https://packages.microsoft.com/config/ubuntu/18.04/prod.list)**]**


## Laravel Supported Database OS Package Repository Manager :: Javascript

```JS
// Laravel Database OS Specific Package Repositories

var package = function(name="", download=true, url=false, os="", distro="", version=false, arch=64, supported=true, command=false, cmd=false){
	this.name = name;
	this.download = download;
	this.url = url;
	this.os = os;
	this.distro = distro;
	this.version = version;
	this.arch = arch;
	this.supported = supported;
	this.command = command;
	this.cmd = cmd;
};

var packages = function(){
	this.distros = [];
	
	this.add = function(distro_package){
		this.distros.push(distro_package);
	}
	
	this.getPackagesByOS(OS=""){
		var filtered_packages = []
		this.distros.each(function(distro_package){
			if(distro_package.os==OS){
				filtered_packages.push(package);
			}
		}
	    return filtered_packages;
	}
	
};

var install_packages = new packages();

/* SQLite Package */
/* MySQL Package */
install_packages.add(new package('sqlite', false, '', 'Windows', 'x86', false, 64, true, false, false));
install_packages.add(new package('sqlite', false, '', 'Max', 'OSX', true, false, 64, false, false));
install_packages.add(new package('sqlite', false, '', 'Linux', 'Ubuntu', false, 64, true, false, false));
install_packages.add(new package('sqlite', false, '', 'Linux', 'Debian', false, 64, true, false, false));
install_packages.add(new package('sqlite', false, '', 'Linux', 'Redhat', false, 64, true, false, false));
install_packages.add(new package('sqlite', false, '', 'Linux', 'Suse', false, 64, true, false, false));

		
/* PostgreSQL Package */
install_packages.add(new package('postgresql',true, 'https://www.enterprisedb.com/postgresql-tutorial-resources-training?uuid=db55e32d-e9f0-4d7c-9aef-b17d01210704', 'Windows','11', false, 64, true, false, false));
install_packages.add(new package('postgresql',true, 'https://www.enterprisedb.com/postgresql-tutorial-resources-training?uuid=f027c016-7c5b-43fd-beb7-59ee43135607', 'Mac', 'OSX', false, 64, true, false, false));
install_packages.add(new package('postgresql', false, false, 'Linux', 'Ubuntu', false, 64, true, false, false));
install_packages.add(new package('postgresql', false, false, 'Linux', 'Debian', false, 64, true, false, false));
install_packages.add(new package('postgresql', false, false, 'Linux', 'Redhat', false, 64, true, false, false));
install_packages.add(new package('postgresql', false, false, 'Linux', 'Suse', false, 64, true, false, false));
		
/* MySQL Package */
install_packages.add(new package('mysql', true, 'https://dev.mysql.com/downloads/file/?id=512697', 'Windows', 'x86', false, 64, true, false, false));
install_packages.add(new package('mysql', true, 'https://dev.mysql.com/downloads/file/?id=512619', 'Max', 'OSX', true, false, 64, false, false));
install_packages.add(new package('mysql', true, 'https://dev.mysql.com/downloads/file/?id=512284', 'Linux', 'Ubuntu', false, 64, true, false, false));
install_packages.add(new package('mysql', true, 'https://dev.mysql.com/downloads/file/?id=512372', 'Linux', 'Debian', false, 64, true, false, false));
install_packages.add(new package('mysql', true, 'https://dev.mysql.com/downloads/file/?id=512536', 'Linux', 'Redhat', false, 64, true, false, false));
install_packages.add(new package('mysql', true, 'https://dev.mysql.com/downloads/file/?id=512416', 'Linux', 'Suse', false, 64, true, false, false));

/* MariaDB Package */
install_packages.add(new package('mariadb', true, 'https://mirrors.xtom.nl/mariadb/mariadb-10.9.3/winx64-packages/mariadb-10.9.3-winx64.msi', 'Windows', '11', false, 64, true, false, false));
install_packages.add(new package('mariadb', true, 'https://mirrors.xtom.nl/mariadb/mariadb-10.9.3/bintar-linux-systemd-x86_64/mariadb-10.9.3-linux-systemd-x86_64.tar.gz', 'Linux', 'x86', false, 64, true, false, false));
		
/* Microsoft SQL Package */
/* MySQL Package */
install_packages.add(new package('mssql', true, 'https://go.microsoft.com/fwlink/?linkid=2199011', 'Windows', '11', false, 64, true, false, false));
install_packages.add(new package('mssql', true, 'https://download.microsoft.com/download/b/9/f/b9f3cce4-3925-46d4-9f46-da08869c6486/msodbcsql18_18.1.1.1-1_amd64.apk', 'Linux', 'Alpine', false, 64, true, false, false));
install_packages.add(new package('mssql', true, 'https://packages.microsoft.com/config/ubuntu/22.04/prod.list', 'Linux', 'Ubuntu', false, 64, true, false, false));
install_packages.add(new package('mssql', true, 'https://packages.microsoft.com/config/debian/9/prod.list', 'Linux', 'Debian', false, 64, true, false, false));
install_packages.add(new package('mssql', true, 'https://packages.microsoft.com/config/rhel/7/prod.repo', 'Linux', 'Redhat', false, 64, true, false, false));
install_packages.add(new package('mssql', true, 'https://packages.microsoft.com/config/sles/11/prod.repo', 'Linux', 'Suse', false, 64, true, false, false));
```
![6uhzbm](https://user-images.githubusercontent.com/89828158/192071914-2658ff07-72a9-45b6-b690-8a0ddc3b2441.jpg)
***
**Previous Page:** [Monolog Logging with Laravel](https://github.com/phendron/Laravel/wiki/Monolog---Logging-with-Laravel) | **Next Page:** [Find installed Databases Application OS Specific](https://github.com/phendron/Laravel/wiki/Find-installed-Databases-Application---OS-Specific)