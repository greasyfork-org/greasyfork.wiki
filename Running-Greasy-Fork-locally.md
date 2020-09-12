Greasy Fork is a Ruby on Rails site running on Passenger/nginx. This method will first describe how to only deploy the Rails portion of the code using the built-in Rails web server. To run with PHP (for the forum), you will need to install Passenger/nginx, which is more difficult.


## Prerequisites

* [Ruby](https://www.ruby-lang.org/) - 2.5.1
* [MySQL](http://www.mysql.com/), including development packages (libmysqlclient-dev) - 5.6.16
* [Sphinx](http://sphinxsearch.com/) - 2.2.11


## Pull the code

The [regular GitHub way](https://help.github.com/articles/fetching-a-remote).


## Gem installation

From the Greasy Fork directory:
* Install bundler - `gem install bundler`
* Install required gems - `bundle install`


## MySQL setup

Start MySQL, log in as root, and run:
```sql
CREATE USER 'yourmysqlusername'@'localhost' IDENTIFIED BY 'yourmysqluserpassword';
CREATE SCHEMA greasyfork;
GRANT ALL ON greasyfork.* TO 'yourmysqlusername'@'localhost';
CREATE SCHEMA greasyforktest;
GRANT ALL ON greasyforktest.* TO 'yourmysqlusername'@'localhost';
```

Now run `mysql -uyourmysqlusername -p greasyfork < db/structure.sql`. This gives you a blank site.

To get some real data in there, download [the public data dump](https://greasyfork.org/data/), then import it: `gunzip -c db.sql.gz | mysql -uyourmysqlusername -p greasyfork`.

## Secret files

Files with passwords and such.

**config/database.yml**
```yml
development:
  adapter: mysql2
  database: greasyfork
  username: yourmysqlusername
  password: yourmysqlpassword
  host: 127.0.0.1
  port: '3306'
  encoding: utf8mb4
  collation: utf8mb4_unicode_ci

test:
  adapter: mysql2
  database: greasyforktest
  username: yourmysqlusername
  password: yourmysqlpassword
  host: 127.0.0.1
  port: '3306'
  encoding: utf8mb4
  collation: utf8mb4_unicode_ci
```

**config/secrets.yml**
```yml
development:
  secret_key_base:  # run rake secret
  devise_secret_key: # also rake secret, but different value than above
  detect_language_api_key:  # optional, for language detection on script update. get a free API key at http://detectlanguage.com/

# values here can be the same as above
test:
  secret_key_base:
  devise_secret_key:
  detect_language_api_key:
```


## Fire it up
* `rake ts:configure` - configure Sphinx
* `indexer -c config/development.sphinx.conf --all` - build sphinx index
* `rake ts:start` - start Sphinx
* `bin/delayed_job start` - start delayed_job
* `rails server` - start the web server
* Go to `http://localhost:3000/`


## Need help?

This was written from memory and likely has errors and omissions. Please file a ticket or [ask in the forum](https://greasyfork.org/forum/) for help.
