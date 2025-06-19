Once initialized, the following methods can be used

## `DB::fetch(...)` and `DB::fetchAll(...)`

These methods accept three parameters:
* query: sql string
* params: a single variable or array of variables for your [prepared statements](https://www.php.net/manual/en/pdo.prepared-statements.php)
* options: an array of options
    * mode: allows passing in [pdo modes](https://phpdelusions.net/pdo/fetch_modes) to replace the default `PDO::FETCH_OBJ`

the difference between the two methods is `fetch` returns a singular result, while `fetchAll` returns an array of 1 to many

## `DB::exec(...)`

Execute a sql query. Meant to be used for insert, update, delete query's while the above methods are for selecting

## `DB::getLastInsertedId()`

returns the [last inserted id](https://www.php.net/manual/en/pdo.lastinsertid.php)

## `DB->getPdo()`

returns the pdo object if you need access to it