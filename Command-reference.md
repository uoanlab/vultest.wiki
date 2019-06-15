In interactive mode, started with the command "ruby console.rb",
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


## set
Set a value into an environment variable.

### TESTDIR variable
The path of the directory in which the configuration files are located.
~~~
vultest > set TESTDIR ../test_dir
~~~

### ATTACKER variable
The IP address or the hostname of the host to carry out the attack.
~~~
CVE-2014-6271> set ATTACKER 192.168.33.10
~~~


## exploit
Carry out the attack against the vulnerable environment.
~~~
CVE-2014-6271> exploit
~~~


## report
Generate an report which describes the environment and the result.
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
