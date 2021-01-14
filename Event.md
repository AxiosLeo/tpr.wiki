> Get details from the [\tpr\Event](https://github.com/AxiosCros/tpr/blob/master/src/Event.php) code.

## Configuration

> The path to the configuration file of `Event` is `Path::config()/events.php`.

- Example

```php
return [
  // <event-name>::<class-full-name>::<function-name>
  'app_end::\app\common\middleware\Handler::runAppEnd'
];
```

```php
namespace app\common\moddleware;

use tpr\server\ServerInterface;

class Handler {
  public function runAppEnd(ServerInterface $app){
    // do something in here
  }
}
```

## Register

- register with class name

```php
\tpr\Event::register(string $event_name, string $class, string $method);
```

- register with object

```php
\tpr\Event::registerWithObj(string $event_name, object $class, string $method);
```

- register with Anonymous functions

```php
\tpr\Event::on(string $event_name, function() {
    echo 'trigger event.';
});
```

## Trigger event

- listen

```php
\tpr\Event::listen(string $event_name, &$data = null, ?\Closure $callback = null);

// usage
$data = 'some data';
\tpr\Event::listen('event_name', $data, function($data, $result){
  var_dump($data, $result);
});
```

- trigger

```php
\tpr\Event::trigger(string $event_name, ...$params);

// usage
\tpr\Event::trigger('event_name', $param0, $param1, $param2);
```

## Get events list

```php
\tpr\Event::get(string $event_name);
```

## Get size of events

```php
\tpr\Event::size(string $event_name);
```

## Delete event with event name

```php
\tpr\Event::delete(string $event_name);
```

## Remove an item from the event list

```php
\tpr\Event::remove(string $event_name, $index = 0);
```

---

## System Events

### CGI

|     event name      |                        params                        |    support version |
| :-----------------: | :--------------------------------------------------: | -----------------: |
|      app_begin      |                 (ServerHandler $app)                 |                    |
|  app_cgi_dispatch   | (string $module, string $controller, string $action) | supported on 5.0.4 |
| app_response_before |                          ()                          |                    |
| app_response_after  |                   (string $result)                   |                    |
|       app_end       |                 (ServerHandler $app)                 |                    |

### CLI

|       event name       |        params        |
| :--------------------: | :------------------: |
|       app_begin        | (ServerHandler $app) |
|    app_load_command    |          ()          |
| app_run_command_before |          ()          |
| app_run_command_after  |          ()          |
|        app_end         | (ServerHandler $app) |

### Special Event

|     event name      |     params     |
| :-----------------: | :------------: |
|   lang_translate    | (string $word) |
| filter_request_data | (array $data)  |

### Usage

```php
\tpr\Event::on('app_end', function(ServerHandler $app){
  // do something in here
});
```
