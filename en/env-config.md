# Env&Config

## Env

> [see detail from code](https://github.com/AxiosCros/tpr/blob/master/src/Env.php)

> Load the `.env` file in the project's root directory at application startup. Other custom env files are loaded by the `\tpr\Env::load` method.

### load env data

```php
\tpr\Env::load($relative_path);
```

> `$relative_path` is the path relative to the root path of the project.

default env file is `.env`

### get env with default value

> from environment variables if not configured in an env file.

```php
\tpr\Env::get($key = null, $default = null);
```

### configuration

- configured on env file

> The structure of the ini file is the same as the `.env` file

```ini
[test]
foo="bar"
```

```php
$env = \tpr\Env::get("test.foo");
// the $env is "bar"
```

- configured on environmental variables

```bash
export TEST_ENV_KEY_NAME="env value"
```

```php
$env = \tpr\Env::get("test.env.key.name");
// the $env is "env value"
```

---

## Config

> [see detail from code](https://github.com/AxiosCros/tpr/blob/master/src/Config.php)

### get configuration

```php
\tpr\Config::get($name = null, $default = null);
```

### set configuration

```php
\tpr\Config::set($name, $value);
```

### load config file

> supported file extensions : ['yaml', 'yml', 'json', 'ini', 'php', 'xml']

```php
\tpr\Config::load($config_dir_path);
```

### load single config file

```php
\tpr\Config::loadFile($config_file_path);
```