### Просмотреть список сработавших почтовых событий
```sql
SELECT * FROM b_event ORDER BY date_insert DESC;
```
### Добавить случайных пользователей в битрикс
```php
function random_str($length) {
    return substr(md5(mt_rand()), 0, $length);
}

global $DB;

for ($i = 1; $i <= 100; $i++) {
    $login = random_str(8);
    $pass = random_str(8);
    $check = random_str(8);
    $email = random_str(3) . "@" . random_str(3) . ".ru";
    $sql = "
        INSERT INTO b_user
            (LOGIN, PASSWORD, CHECKWORD, ACTIVE, EMAIL)
        VALUES
            ('" . $login . "', '" . $pass . "', '" . $check . "', 'Y', '" . $email . "');";
    $DB->Query($sql);
}
```

### Добавить случайных пользователей в битрикс (с именем)
```php
function random_str($length) {
    return substr(md5(mt_rand()), 0, $length);
}

global $DB;

for ($i = 1; $i <= 100; $i++) {
    $login = random_str(8);
    $pass = random_str(8);
    $check = random_str(8);
    $email = random_str(3) . "@" . random_str(3) . ".ru";
	$name  = "name" . $i;
    $sql = "
        INSERT INTO b_user
            (LOGIN, PASSWORD, CHECKWORD, ACTIVE, EMAIL, NAME)
        VALUES
            ('" . $login . "', '" . $pass . "', '" . $check . "', 'Y', '" .  $email . "', '" . $name . "');";
    $DB->Query($sql);
}

```

### Проверить установлен ли модуль не подключая его
```php
IsModuleInstalled("sale");
```