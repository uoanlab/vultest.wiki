## Startup vultest
<img width="726" alt="startup" src="https://user-images.githubusercontent.com/19908215/49854870-e2186380-fe2e-11e8-848d-caaed2147ff7.png">

## Execute test of vulnerability by option
### Local attack
#### Example CVE-2014-1318
![スクリーンショット 2019-05-02 15 12 16](https://user-images.githubusercontent.com/19908215/57058844-02b55d00-6ced-11e9-9171-1de74e967da5.png)

### Remote attack
#### Example CVE-2017-11467
![スクリーンショット 2019-05-02 15 26 45](https://user-images.githubusercontent.com/19908215/57059129-c2ef7500-6cee-11e9-8c95-70335e569add.png)

## Execute test of vulnerability by command line tool
### Remote attack<br>
We have to start up the attack machine. It can have Metasploit. I recommend using Kali Linux by attack machine.<br>
#### Example CVE-2014-6271
I make attack machine with IP address is 192.168.57.77<br>
 
##### vultest
<img width="824" alt="test" src="https://user-images.githubusercontent.com/19908215/49855169-b8137100-fe2f-11e8-8723-70fa93327ea6.png">

#### attack machine (Kali Linux)
![kali-linux](https://user-images.githubusercontent.com/19908215/49859296-89e75e80-fe3a-11e8-9b55-82ce25644a04.png)

### Local attack<br>
#### Example CVE-2016-4557

##### vultest
<img width="1045" alt="local_vultest" src="https://user-images.githubusercontent.com/19908215/49858311-eb59fe00-fe37-11e8-9e02-b1a910f22996.png">

##### vulnerable environment
<img width="845" alt="vulenv" src="https://user-images.githubusercontent.com/19908215/49858425-37a53e00-fe38-11e8-9584-14102395dcf1.png">

## Execute a vulnerable environment
It executes after test of vulnerablity

### Example CVE-2016-4557
<img width="929" alt="local_report" src="https://user-images.githubusercontent.com/19908215/49860554-62de5c00-fe3d-11e8-902b-91e3f7bf3c9e.png">





