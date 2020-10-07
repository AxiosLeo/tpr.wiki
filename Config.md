## Config

> [see detail from code](https://github.com/AxiosCros/tpr/blob/master/src/Config.php)

### Get configuration

```php
\tpr\Config::get($name = null, $default = null);
```

### Set configuration

```php
\tpr\Config::set($name, $value);
```

### Load config file

> supported file extensions : ['yaml', 'yml', 'json', 'ini', 'php', 'xml']

```php
\tpr\Config::load($config_dir_path);
```

### Load single config file

```php
\tpr\Config::loadFile($config_file_path);
```