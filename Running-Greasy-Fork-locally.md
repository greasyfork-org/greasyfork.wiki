Greasy Fork is a Ruby on Rails site running on Passenger/nginx. This describes one way to run it locally; alternate ways with alternate software (Apache instead of nginx, PosgreSQL instead of MySQL) probably work. Where version numbers are provided, this indicates the versions in use by greasyfork.org, which are likely not hard requirements.

Currently, there is no extract of the data (users, scripts) from greasyfork.org available - you'll end up with a blank site.

## Prerequisites

* [Ruby](https://www.ruby-lang.org/en/) - 2.0.0 (suggested to be installed within [rvm](https://rvm.io/) - 1.25.18)
* [MySQL](http://www.mysql.com/), including development packages (libmysqlclient-dev) - 5.6.16
* [Sphinx](http://sphinxsearch.com/) - 2.2.7
* Java - only needed to run precompilation of static files


## Pull the code

The [regular GitHub way](https://help.github.com/articles/fetching-a-remote).


## Gem installation

From the Greasy Fork directory:
* Install bundler - `gem install bundler`
* Install required gems - `bundle install`
* Install passenger - `gem install passenger`
* Run `passenger-install-nginx-module` and do what it says


## MySQL setup

Start MySQL, log in as root, and run:
```sql
CREATE USER 'yourmysqlusername'@'localhost' IDENTIFIED BY 'yourmysqluserpassword';
CREATE SCHEMA greasyfork;
GRANT ALL ON greasyfork.* TO 'yourmysqlusername'@'localhost';
CREATE SCHEMA greasyforktest;
GRANT ALL ON greasyforktest.* TO 'yourmysqlusername'@'localhost';
```

Now run `mysql -uyourmysqlusername -p greasyfork < db/structure.sql`.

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

**config/initializers/secret_token.rb**
```ruby
Greasyfork::Application.config.secret_key_base = '' # XXX run 'rake secret' and put that value here
```

**config/initializers/detect_language.rb**

This is only necessary for the language detection feature when posting scripts.
```ruby
DetectLanguage.configure do |config|
  config.api_key = "" # get a free API key at http://detectlanguage.com/
end
```

**config/initializers/devise_secret.rb**
```ruby
Devise.setup do |config|
  # The secret key used by Devise. Devise uses this key to generate
  # random tokens. Changing this key will render invalid all existing
  # confirmation, reset password and unlock tokens in the database.
  config.secret_key = '' # XXX rake secret here too!
end
```
**config/initializers/omniauth.rb**

This is only necessary for external sign-in providers. This is a sample that includes only BrowserID.
```ruby
require 'omniauth'

Rails.application.config.middleware.use OmniAuth::Builder do
        # failure_path: https://github.com/intridea/omniauth-browserid/issues/2#issuecomment-16500464
        provider :browser_id, :failure_path => '/auth/failure2'
end
Rails.application.config.available_auths = {
        'browser_id' => 'Persona'
}
OmniAuth.config.on_failure = Proc.new { |env|
  OmniAuth::FailureEndpoint.new(env).redirect_to_failure
}
```

## Forum
Greasy Fork runs [Vanilla](http://vanillaforums.org/) 2.1 as its forum software. Setting this up is optional to running the rest of the site. Without it, there will be no feedback possible on scripts. If you choose to install Vanilla, configure it to use the "greasyfork" schema. The tables will already be there from running db/structure.sql.


## Fire it up
* `rake ts:config` - configure Sphinx
* `rake ts:start` - start Sphinx
* `bin/delayed_job` - start delayed_job
* `sudo /opt/nginx/sbin/nginx` - start nginx


## Need help?
This was written from memory and likely has errors and omissions. Please file a ticket or [ask in the forum](https://greasyfork.org/forum/) for help.