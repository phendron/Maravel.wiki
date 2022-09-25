## Networking, Ports, PHP & Artisan

Since PHP 8 Developers are able to take advantage of (DPS) Dynamic Port Selection within PHP Built-In Server.

### That's cool so how do we use DPS?

Running PHP's Built in server from the command line with the follow spins up a server with a Dynamically Selected Unused Port.

`php -S [HOST]:[PORT]`
`php -S localhost:0`

Where specifying `0` as the port number instructs PHP's Built-In server to use DSP.

### Wow so we can use this new DSP thing with Laravel's Artisan, right?........ Right?

Well at the time of writing this @ 21:28 on Sunday Night on the 18th September 2022 the answer is, Noooooooo!

![6tuhfb](https://user-images.githubusercontent.com/89828158/190926968-1d6f8ccb-a055-4ebb-8aed-300f15ce056b.jpg)

### So if we cant use DPS then what are we going to do Brain? The same thing we do every night pinky.... Use the Monte Carlo Method.

To overcome the issue of port selection we can use the methods we have previously developed in finding running Laravel Application process's & devise a method of Dynamic Port Selection based on known Ports mixed with the Monte Carlo Method of random sampling.

![6tunsf](https://user-images.githubusercontent.com/89828158/190928582-723ac9e3-77ec-44ee-b8ed-866d2705e71f.jpg)

## Coding a Dynamic Port Selection Method

Firstly we use the methods previously discussed in finding running Laravel processes on Different OS's to retreive Ports used by Running Laravel Instances.

```php
public function lockedLaravelPorts(){
		$projects = $this->refreshAppList();
		$ports = [];
		foreach($projects as $project){
		    $process_info = $this->findProcess($project);
			if($process_info){
			if(array_key_exists('port', $process_info)){
			if(is_numeric($process_info['port'])){
				$ports[] = $process_info['port'];
			}
			}
			}
		}
		if(count($ports)==0){
			$ports=false;
		}
		return $ports;
	}
```

Next we use Information from regulated standards concerning Restricted, unused & Private / Non-Reserved Ports.

Where Restricted Ports are reserved for commonly used application such as FTP, SFTP, SSH, SMTP, POP, TCP, UDP et al. These Ports fall within the range of 0 -1023. 

Unused Ports (Ports that are free to be allocated by other non-standard applications / process) are in the range of 1024 - 41951. 

Private . Non-Reserved Ports that deal usual with Interconnection on LAN, SLAN, PLAN & other Private Network Types that are non-public facing are in the range of 41952 - 65535.

With the port ranges from 1024 - 65535 that we are free to allocate on a system & least likely to lead to PORT Clashing issues together with the list of running Laravel Instance Ports. We can generate a random number within the range of 1024 - 65535 & compare it against our laravel instance list if the number we choose at random is not contained within the list the number is attempted to run our Laravel Instance.

```php
	/*
	Commonly Used Restricted Port Range: 0 - 1023;
	Normal Registered Port Range: 1024 - 41951;
	Private / Non-Reserved Port Range: 41952 - 65535;
	Reference: https://www.sciencedirect.com/topics/computer-science/registered-port
	*/
	public function dynamicPortSelection(){
		$lockedPorts = $this->lockedLaravelPorts();
		$port = false;
		while(true){
		$randPort = rand(1023, 65535);
		if(!in_array($randPort, $lockedPorts)){
			$port = $randPort;
			break;
		}
		}
		return $port;
	}
```

***
**Previous Page:** [Environment Configuration In Laravel](https://github.com/phendron/Maravel/wiki/Environment-Configuration-In-Laravel) | **Next Page:** [Monolog Logging with Laravel](https://github.com/phendron/Maravel/wiki/Monolog---Logging-with-Laravel)