There are two modes to execute: batch and interactive.


## Default Host configuration for vulnerable environments
* username: vagrant
* password: vagrant
* IP address: 192.168.177.177


## Batch execution

### Local attack, CVE-2014-1318 as an example
![Local attack, CVE-2014-1318](https://user-images.githubusercontent.com/19908215/73161017-db7da600-412d-11ea-944e-191b9535fba0.png)

### Remote attack, CVE-2019-0708 as an example
![Remote attack, CVE-2019-0708](https://user-images.githubusercontent.com/19908215/73161522-0c120f80-412f-11ea-9597-6f86f23e1cb2.png)



***

## Interactive execution

## Launch vultest
<img width="560" alt="スクリーンショット 2019-11-22 14 10 44" src="https://user-images.githubusercontent.com/19908215/73161701-80e54980-412f-11ea-802a-eeb7b8c9596b.png">


### Remote attack, CVE-2014-6271 as an example
Before the test, you need to start a host to carry out an attack.
Currently, only Metasploit is supported as an attack tool.
We recommend Kali Linux, as a virtual machine if desired.

Let's say IP address of the attack host is 192.168.57.77.

![Remote attack CVE-2014-6271](https://user-images.githubusercontent.com/19908215/69400143-0addf400-0d34-11ea-8143-547cc27ba742.png)


### Local attack, CVE-2015-1318 as an example
![Local attack, CVE-2015-1318](https://user-images.githubusercontent.com/19908215/69403199-534ddf80-0d3d-11ea-9219-c3cc2382eb5a.png)


## Report the test
![Report CVE-2014-6271](https://user-images.githubusercontent.com/19908215/69400545-6bb9fc00-0d35-11ea-824c-1d4d81c62338.png)