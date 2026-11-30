

```
CREATE DATABASE db_learn_laravel_13 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

  

CREATE USER 'learn_laravel_user'@'localhost' IDENTIFIED BY 'password_yang_kuat';

GRANT SELECT, INSERT, UPDATE, DELETE ON db_learn_laravel_13.* TO 'learn_laravel_user'@'localhost';

GRANT CREATE, ALTER, DROP, INDEX ON db_learn_laravel_13.* TO 'learn_laravel_user'@'localhost';

GRANT REFERENCES ON db_learn_laravel_13.* TO 'learn_laravel_user'@'localhost';

FLUSH PRIVILEGES;
```



untuk course learn sql

```
CREATE DATABASE IF NOT EXISTS bookstore CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER IF NOT EXISTS 'learn_sql_user'@'localhost' IDENTIFIED BY 'password_yang_kuat';

ALTER USER 'learn_sql_user'@'localhost' IDENTIFIED BY 'password_yang_kuat';

GRANT SELECT, INSERT, UPDATE, DELETE ON bookstore.* TO 'learn_sql_user'@'localhost';

GRANT CREATE, ALTER, DROP, INDEX ON bookstore.* TO 'learn_sql_user'@'localhost';

GRANT REFERENCES ON bookstore.* TO 'learn_sql_user'@'localhost';

GRANT CREATE VIEW, SHOW VIEW ON bookstore.* TO 'learn_sql_user'@'localhost';

FLUSH PRIVILEGES;
```




untuk course ci3

```
CREATE DATABASE db_ci3 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'ci3_user'@'localhost' IDENTIFIED BY 'password_yang_kuat';

GRANT SELECT, INSERT, UPDATE, DELETE ON db_ci3.* TO 'ci3_user'@'localhost';

GRANT CREATE, ALTER, DROP, INDEX ON db_ci3.* TO 'ci3_user'@'localhost';

GRANT REFERENCES ON db_ci3.* TO 'ci3_user'@'localhost';

FLUSH PRIVILEGES;
```



untuk course php oop

```
CREATE DATABASE db_php_oop CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'oop_user'@'localhost' IDENTIFIED BY 'password_yang_kuat';

GRANT SELECT, INSERT, UPDATE, DELETE ON db_php_oop.* TO 'oop_user'@'localhost';

GRANT CREATE, ALTER, DROP, INDEX ON db_php_oop.* TO 'oop_user'@'localhost';

GRANT REFERENCES ON db_php_oop.* TO 'oop_user'@'localhost';

FLUSH PRIVILEGES;
```



untuk course learn php for beginner

```
CREATE DATABASE db_learn_php CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'learn_php_user'@'localhost' IDENTIFIED BY 'password_yang_kuat';

GRANT SELECT, INSERT, UPDATE, DELETE ON db_learn_php.* TO 'learn_php_user'@'localhost';

GRANT CREATE, ALTER, DROP, INDEX ON db_learn_php.* TO 'learn_php_user'@'localhost';

GRANT REFERENCES ON db_learn_php.* TO 'learn_php_user'@'localhost';

FLUSH PRIVILEGES;
```


untuk project lms
```

CREATE DATABASE db_lms CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'lms_user'@'localhost' IDENTIFIED BY 'password_yang_kuat';

GRANT SELECT, INSERT, UPDATE, DELETE ON db_lms.* TO 'lms_user'@'localhost';

GRANT CREATE, ALTER, DROP, INDEX ON db_lms.* TO 'lms_user'@'localhost';

GRANT REFERENCES ON db_lms.* TO 'lms_user'@'localhost';

FLUSH PRIVILEGES;
```

testing project lms
```
CREATE DATABASE db_lms_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'lms_test_user'@'localhost' IDENTIFIED BY 'password_yang_kuat';

GRANT SELECT, INSERT, UPDATE, DELETE ON db_lms_test.* TO 'lms_test_user'@'localhost';

GRANT CREATE, ALTER, DROP, INDEX ON db_lms_test.* TO 'lms_test_user'@'localhost';

GRANT REFERENCES ON db_lms_test.* TO 'lms_test_user'@'localhost';

FLUSH PRIVILEGES;
```

untuk artikel rust crud blog (axum + mysql)
```
CREATE DATABASE db_rust_blog CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

CREATE USER 'rust_blog_user'@'localhost' IDENTIFIED BY 'secret_password';

GRANT SELECT, INSERT, UPDATE, DELETE ON db_rust_blog.* TO 'rust_blog_user'@'localhost';

GRANT CREATE, ALTER, DROP, INDEX ON db_rust_blog.* TO 'rust_blog_user'@'localhost';

GRANT REFERENCES ON db_rust_blog.* TO 'rust_blog_user'@'localhost';

FLUSH PRIVILEGES;
```
