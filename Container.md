> The core code of the TPR framework mostly uses container registration , you can change or replace any class object .

## TPR system container

- `Container::dispatch()`
  - return type : [tpr\core\Dispatch](https://github.com/AxiosCros/tpr/blob/master/src/core/Dispatch.php)
- `Container::config()`
  - return type : [tpr\core\Config](https://github.com/AxiosCros/tpr/blob/master/src/core/Config.php)
- `Container::request()`
  - return type : [tpr\core\Request\RequestInterface](https://github.com/AxiosCros/tpr/blob/master/src/core/request/RequestInterface.php)
- `Container::response()`
  - return type : [tpr\core\Response](https://github.com/AxiosCros/tpr/blob/master/src/core/Response.php)
- `Container::app()`
  - return type : [tpr\server\ServerInterface](https://github.com/AxiosCros/tpr/blob/master/src/server/ServerInterface.php)
- `Container::lang()`
  - return type : [tpr\core\Lang](https://github.com/AxiosCros/tpr/blob/master/src/core/Lang.php)
- `Container::validator()`
  - return type : [Rakit\Validation\Validator](https://github.com/rakit/validation/blob/master/src/Validator.php)
- `Container::template()`
  - return type : [Twig\Environment](https://github.com/twigphp/Twig/blob/3.x/src/Environment.php)

## Usage

-  Bind

```php
use tpr\Container;

// bind with class name
Container::bind(string $name, string $class_name, ...$params);

// bind with object
Container::bindWithObj(string $name, object $object);

// bind if container is not exist
Container::bindNX(string $name, string $class_name, array $params = []);
Container::bindNXWithObj(string $name, object $object);

// Batch bind
Container::import([
    'container-name' => <ContainerClassName> // not bind if the container is already bind.
])

// as array
$container = new tpr\Container;
$container["<contaniner-name>"] = $class_name;
$container["<contaniner-name>"] = $object;
```

- Get

```php
// use method
Container::get(string $container_name);

// as array
$container = new tpr\Container;
$container["<contaniner-name>"];
```

- Has

```php
// use method
Container::has(string $container_name);

// as array
$container = new tpr\Container;
isset($container["<contaniner-name>"]);
```

- Delete

```php
// use method
Container::delete(string $container_name);

// as array
$container = new tpr\Container;
unset($container["<contaniner-name>"]);
```