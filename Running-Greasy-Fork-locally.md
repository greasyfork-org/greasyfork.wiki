Greasy Fork is a Ruby on Rails site running on Puma/nginx. This guide covers running the application locally with the Rails development server.

## Prerequisites

- [Ruby](https://www.ruby-lang.org/) — see `Gemfile` for the current version
- [MariaDB](https://mariadb.org/), including development packages — 10.11 or compatible
- [Elasticsearch](https://www.elastic.co/elasticsearch) — 8.x
- [Node.js](https://nodejs.org/) and [Yarn](https://yarnpkg.com/)
- [libvips](https://www.libvips.org/)

## Pull the code

Clone the repository using the [standard GitHub workflow](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

## Install dependencies

From the Greasy Fork directory:

```bash
gem install bundler
bundle install
bin/yarn
```

## MariaDB setup

Start MariaDB, log in as root, and create a local user and databases:

```sql
CREATE USER 'greasyfork'@'localhost' IDENTIFIED BY 'password';
CREATE SCHEMA greasyfork;
CREATE SCHEMA greasyforktest;
GRANT ALL ON greasyfork.* TO 'greasyfork'@'localhost';
GRANT ALL ON greasyforktest.* TO 'greasyfork'@'localhost';
```

Use your own password instead of `password`.

Create `config/database.yml`:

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
  username: greasyfork
  password: password
  encoding: utf8mb4
  database: greasyforktest
```

Do not commit local credentials.

## Prepare the application

Make sure Elasticsearch is running, then run:

```bash
bin/setup --skip-server
```

This installs any missing Ruby dependencies, prepares the development database, and clears old logs and temporary files.

## Run Greasy Fork

Start Rails:

```bash
bin/dev
```

Open `http://localhost:3000/`.

When working on frontend assets, run Vite in a second terminal:

```bash
bundle exec vite dev
```

## Testing

Run the complete Rails test suite:

```bash
bin/rails test:all
```

Or run the regular and system tests separately:

```bash
bin/rails test
bin/rails test:system
```

## Need help?

If this guide is incomplete or incorrect, [file an issue](https://github.com/greasyfork-org/greasyfork/issues) or [ask in the forum](https://greasyfork.org/discussions/).
