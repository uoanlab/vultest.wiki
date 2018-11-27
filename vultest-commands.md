## test <br>
Create vulnerabile environment for preparing test <br>
For exsample, prepare CVE-2014-6271
~~~
test CVE-2014-6271
~~~ 

## exit
Quite vultest
~~~
exit
~~~ 

## set
set vulnerable environmental directory <br>
For example, a path or test directory is ../test_dir <br>
~~~
bash-3.2$ ruby console.rb
 __  __     __  __      __         ______    ____       ____        ______
/\ \/\ \   /\ \/\ \    /\ \       /\__  _\  /\  _`\    /\  _`\     /\__  _\
\ \ \ \ \  \ \ \ \ \   \ \ \      \/_/\ \/  \ \ \_\_\  \ \,\_\_\   \/_/\ \/
 \ \ \ \ \  \ \ \ \ \   \ \ \  __    \ \ \   \ \  _\_   \/_\__ \      \ \ \
  \ \ \_/ \  \ \ \_\ \   \ \ \_\ \    \ \ \   \ \ \_\ \   /\ \_\ \     \ \ \
   \ `\___/   \ \_____\   \ \____/     \ \_\   \ \____/   \ `\____\     \ \_\
    `\/__/     \/_____/    \/___/       \/_/    \/___/     \/_____/      \/_/


vultest > set TESTDIR ../test_dir
~~~
set attack machine<br>
For exsample, IP address of attack machine is 192.168.33.10 <br>
~~~
set ATTACKER 192.168.33.10
~~~

## exploit
Attck vunerable environment
~~~
exploit
~~~

