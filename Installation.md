## Install vultest-db, a configuration metadata database.
~~~
$ mkdir vultest-tool
$ cd vultest-tool
$ git clone --depth 1 https://github.com/uoanlab/vultest-db.git
$ cd vultest-db
$ bundle install --path vendor/bundle
$ ruby setup.rb
~~~

## Install vultest.
~~~
$ cd vultest-tool
$ git clone --depth 1 https://github.com/uoanlab/vultest.git
$ cd vultest
$ bundle install --path vendor/bundle
~~~
