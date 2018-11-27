## test <br>
Create vulnerabile environment for preparing test <br>
For exsample, prepare CVE-2014-6271
~~~
vultest> test CVE-2014-6271
~~~ 

## exit
Quite vultest
~~~
vultest> exit
~~~ 

## set
set vulnerable environmental directory <br>
For example, a path or test directory is ../test_dir <br>
~~~
vultest > set TESTDIR ../test_dir
~~~
set attack machine<br>
For exsample, IP address of attack machine is 192.168.33.10 with testing CVE-2014-6271 <br>
~~~
CVE-2014-6271> set ATTACKER 192.168.33.10
~~~

## exploit
Attack vulnerable environment<br>
For example, attack with testing CVE-2014-6271
~~~
CVE-2014-6271> exploit
~~~

## report
Readout vulnerable report and vulnerable validation
For example, testing CVE-2014-6271
~~~
CVE-2014-6271 > report
~~~

## destroy
Destory vulnerable environment
~~~
vultest > destroy
~~~

## back
Fish testing the current vulnerability<br>
For example, fish testing CVE-2014-6271
~~~
CVE-2014-6271 > back
vultest > 
~~~

