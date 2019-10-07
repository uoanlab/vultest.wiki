In interactive mode, started with the command "ruby vultest.rb",
the system displays an initial message and 
then a prompt indicating it is ready to accept commands.

This page provides an interactive command reference.



## test
Create a vulnerable environment for the given CVE ID.
~~~
vultest> test CVE-2014-6271
~~~ 

It follows an option setting phase.
If the command is success, the prompt is changed to the CVE ID.


## exit
Exit the system.
~~~
vultest> exit
~~~ 


----
## set
Set a value into an environment variable.

### Variables
* TESTDIR: The path of the directory in which the configuration files are located.
~~~
vultest > set TESTDIR ../test_dir
~~~

* ATTACKHOST: The IP address or the hostname of the host to carry out the attack.
~~~
CVE-2014-6271> set ATTACKHOST 192.168.33.10
~~~

* ATTACKUSER: The user of the attack machine. The default is root
~~~
CVE-2014-6271> set ATTACKUSER attacker
~~~

* ATTACKPASSWD: The password of the login user of the attack machine. The default is toor.
~~~
CVE-2014-6271> set ATTACKPASSWD attacker
~~~

----

### TESTDIR variable
The path of the directory in which the configuration files are located.
~~~
vultest > set TESTDIR ../test_dir
~~~

### ATTACKHOST variable
The IP address or the hostname of the host to carry out the attack.
~~~
CVE-2014-6271> set ATTACKHOST 192.168.33.10
~~~

### ATTACKUSER variable
The user of the attack machine. The default is root
~~~
CVE-2014-6271> set ATTACKUSER attacker
~~~

### ATTACKPASSWD variable
The password of the login user of the attack machine. The default is toor.
~~~
CVE-2014-6271> set ATTACKPASSWD attacker
~~~

----

## exploit
Carry out the attack against the vulnerable environment.
~~~
CVE-2014-6271> exploit
~~~


## report
Generate a report which describes the environment and the result.
~~~
CVE-2014-6271 > report
~~~

## destroy
Destroy the vulnerable environment.
~~~
vultest > destroy
~~~


## back
Finish the current test.
~~~
CVE-2014-6271 > back
vultest > 
~~~
