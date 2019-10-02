Note: the versions listed are just tested and not limited to.

## Virtualization
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
  - version: 6.0.12
- [VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads)
  - version: 6.0.12
- [Vagrant](https://www.vagrantup.com/)
  - version: 2.2.5


## Ruby
See also "Ruby installation guide" section below.
- [Ruby](https://www.ruby-lang.org/downloads/)
  - version: 2.6.3
- [RubyGems](https://rubygems.org/pages/download)
  - version: 3.0.3
- [Bundler](https://rubygems.org/gems/bundler)
  - version: 1.17.2


## Attack
- [Metasploit](https://github.com/rapid7/metasploit-framework)


## Metadata repository
- [vultest-db](https://github.com/uoanlab/vultest-db)


## Others
- wget
- unzip


***

## Ruby installation guide
To install Ruby environment for local user, follow the following steps.

1. Install rbenv and ruby-build.
~~~
$ git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
~~~

2. Execute rbenv.
~~~
export PATH=$HOME/.rbenv/bin:$PATH
eval "$(rbenv init -)"
~~~
PATH environment variable should be set in shell configure file for later use 
(.bashrc, .zshrc, .profile).

3. Install Ruby and gem.
Install the specific version, say 2.6.3.
~~~
$ rbenv install 2.6.3
~~~

4. Set the version of Ruby.
~~~
$ rbenv global 2.6.3
~~~

5. Install Bundler.
~~~
$ gem install bundler
~~~ 

### See also:
- https://qiita.com/HayneRyo/items/d493a2b3cec2322f167c (Japanese)
