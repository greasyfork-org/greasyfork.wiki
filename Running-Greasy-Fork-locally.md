Greasy Fork is a Ruby on Rails site running on puma/nginx. This method will first describe how to only deploy the Rails portion of the code using the built-in Rails web server.


## Prerequisites

* [Ruby](https://www.ruby-lang.org/) - see `Gemfile` for the current version.
* [MariaDB](https://mariadb.org/), including development packages - 10.11.14 (though the specific version probably doesn't matter)
* [Elasticsearch](https://www.elastic.co/elasticsearch) - 8.x


## Pull the code

The [regular GitHub way](https://help.github.com/articles/fetching-a-remote).


## Gem installation

From the Greasy Fork directory:
* Install bundler - `gem install bundler`
* Install required gems - `bundle install`


## MariaDB setup

Start MariaDB log in as root, and run:
```sql
CREATE USER 'yourmysqlusername'@'localhost' IDENTIFIED BY 'yourmysqluserpassword';
CREATE SCHEMA greasyfork;
GRANT ALL ON greasyfork.* TO 'yourmysqlusername'@'localhost';
CREATE SCHEMA greasyforktest;
GRANT ALL ON greasyforktest.* TO 'yourmysqlusername'@'localhost';
```

Now run `mysql -uyourmysqlusername -p greasyfork < db/structure.sql`. This gives you a blank site.

## Secret files

Files with passwords and such.

**config/database.yml**
```yml
development:
  adapter: mysql2
  host: localhost
  username: greasyfork
  password: password
  encoding: utf8mb4
  database: greasyfork

test:
  adapter: mysql2
  host: localhost
  username: greasyforktest
  password: password
  encoding: utf8mb4
  database: greasyforktest
```

## Fire it up
* `rails server` - start the web server
* Go to `http://localhost:3000/`

## Testing

`rails test:all`


## Need help?

This was written from memory and likely has errors and omissions. Please file a ticket or [ask in the forum](https://greasyfork.org/discussions/) for help.
