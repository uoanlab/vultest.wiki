
## Virtual Machine Tool
- VirtualBox (version 5.2.22)
  - version: 5.2.22
  - URL:     https://www.virtualbox.org/wiki/Downloads
- VirtualBox Extension Pack
  - version: 5.2.22
  - URL:     https://download.virtualbox.org/virtualbox/5.2.22/Oracle_VM_VirtualBox_Extension_Pack-5.2.22.vbox-extpack
- Vagrant 
  - version: 2.1.2
  - URL:     https://www.vagrantup.com/
## Software about Computer Language
- ruby   
  - version: 2.5.3
　　　　- 
- gem    
  - version: 2.7.6
- bundler 
  - version:         1.17.1
### Installation Procedure

**Installation with source code**<br>
The following methods are that we install ruby with an environment of a local user.<br>
Reference is https://qiita.com/HayneRyo/items/d493a2b3cec2322f167c (Japanese) . <br>
1. Install rbenv and ruby-build
~~~
$ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
~~~

2. Set PATH<br>
Write the following with configure file (.bashrc, .zshrc, .profile).
~~~
export PATH=HOME/.rbenv/bin:$PATH
eval "$(rbenv init -)"
~~~

3. Install ruby and gem<br>
Install ruby which is version of 2.5.3. <br>
If we installed ruby, we can use gem. <br>
~~~
$ rbenv install 2.5.3
~~~

4. A set version of ruby
~~~
$ rbenv global 2.5.3
~~~

5. Install Bundler
~~~
$ gem install bundler
~~~ 

## Software
- wget
- unzip

## Attack tool
- Metasploit
  - URL: https://github.com/rapid7/metasploit-framework
## Repository 
- vultest-db 
  - URL: https://github.com/uoanlab/vultest-db.git