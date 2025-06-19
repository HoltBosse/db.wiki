To Connect to the db, the following method is used

```php
DB::createInstance($dsn, $username, $password);
```

the parameters are as followed
* dsn: `Data Source Name` for connecting to the sql db, see your data base pdo documentation - example [MYSQL](https://www.php.net/manual/en/ref.pdo-mysql.connection.php)
* username: string of the db user
* password: string of the db user's password