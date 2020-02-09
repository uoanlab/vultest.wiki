There are two modes to execute: batch and interactive.


## Default Host configuration for vulnerable environments
* username: vagrant
* password: vagrant
* IP address: 192.168.177.177


## Batch execution

### Local attack, CVE-2014-1318 as an example
![Local attack, CVE-2014-1318](https://user-images.githubusercontent.com/19908215/74097604-2c8b9200-4b51-11ea-93bc-8119a88c3ec5.png)

### Remote attack, CVE-2019-0708 as an example
![Remote attack, CVE-2019-0708](https://user-images.githubusercontent.com/19908215/74097722-fea74d00-4b52-11ea-92d5-2fe7d67b340a.png)

***

## Interactive execution

## Launch vultest
<img width="560" alt="スクリーンショット 2019-11-22 14 10 44" src="https://user-images.githubusercontent.com/19908215/74097769-8beaa180-4b53-11ea-8d0f-d1f3de13a3c7.png">

### Remote attack, CVE-2014-6271 as an example
Before the test, you need to start a host to carry out an attack.
Currently, only Metasploit is supported as an attack tool.
We recommend Kali Linux, as a virtual machine if desired.

Let's say IP address of the attack host is 192.168.57.77.

![Remote attack CVE-2014-6271](https://user-images.githubusercontent.com/19908215/74098041-b5f19300-4b56-11ea-9f34-bb72da723fa5.png)


### Local attack, CVE-2015-1318 as an example
![Local attack, CVE-2015-1318](https://user-images.githubusercontent.com/19908215/73163353-2b12a080-4133-11ea-8a69-3b7540f96523.png)


## Report the test
![Report CVE-2014-6271](https://user-images.githubusercontent.com/19908215/74098055-e20d1400-4b56-11ea-8b7d-0614185d5b07.png)