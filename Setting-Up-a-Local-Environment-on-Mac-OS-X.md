* To run WordPress locally on Mac OS X try [MAMP](http://codex.wordpress.org/Installing_WordPress_Locally_on_Your_Mac_With_MAMP).
* This template requires Postgres as the local database so install [Postgres.app](http://postgresapp.com/)
* Open psql, from the menubar elephant icon, and run...

```
CREATE DATABASE wordpress;
CREATE USER wordpress WITH PASSWORD 'wordpress';
GRANT ALL PRIVILEGES ON DATABASE wordpress to wordpress;
```

* In wp-config.php, make sure the end of this line:

```
$db = parse_url($_ENV["DATABASE_URL"] ? $_ENV["DATABASE_URL"] : "postgres://wordpress:wordpress@localhost:5432/wordpress");
```

matches the database and user that you just created.

* Start MAMP and open http://localhost/wp-admin/ in a browser.

**Make sure to add this folder to the htdocs folder within MAMP. Otherwise it will not run locally.**
