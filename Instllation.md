
## Utility
~~~
mkdir vultest-tool
~~~

## Install vultest-db
Install the database of the configuration of vultest
~~~
cd vultest-tool
git clone --depth 1 https://github.com/uoanlab/vultest-db.git
cd vultest-db
bundle install --path vendor/bundle
ruby startup.rb
~~~

## Install vultest
~~~
cd vultest-tool
git clone --depth 1 https://github.com/uoanlab/vultest.git
cd vultest
bundle install --path vendor/bundle
~~~