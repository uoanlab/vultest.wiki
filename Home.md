# Vultest

## Overview
Automatic test of vulnerabilities<br>
脆弱性の自動テスト<br>

## Necessarily Software and Tool
### Virtual Machine Tool
- VirtualBox (version 5.2.22)
- Vagrant    (version 2.1.2)
### Software about Computer Language
- ruby   (version 2.5.3)
- gem    (version 2.7.6)
- bundle (version 1.17.1)
### Repsitory 
- vultest-db (https://github.com/uoanlab/vultest-db.git)

## Install vultest and vultest-db
- Utility
~~~
mkdir vultest-tool
~~~

- Install vultest-db
~~~
cd vultest-tool
git clone --depth 1 https://github.com/uoanlab/vultest-db.git
cd vultest-db
ruby startup.rb
~~~

- Install vultest
~~~
cd vultest-tool
git clone --depth 1 https://github.com/uoanlab/vultest.git
cd vultest
bundle install --path vendor/bundle
~~~

## Usage
### Start up 
~~~
ruby console.rb
~~~

### Commands

#### test <br>
Create vulnerabile environment for preparing test <br>
For exsample, prepare CVE-2014-6271
~~~
test CVE-2014-6271
~~~ 

#### exit
Quite vultest
~~~
exit
~~~ 

#### set
set vulnerable environmental directory <br>
For example, a path or test directory is ../test_dir <br>
~~~
set TESTDIR ../test_dir
~~~
set attack machine<br>
For exsample, IP address of attack machine is 192.168.33.10 <br>
~~~
set ATTACKER 192.168.33.10
~~~

#### exploit
Attck vunerable environment
~~~
exploit
~~~

