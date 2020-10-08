> Get details from the [\tpr\Event](https://github.com/AxiosCros/tpr/blob/master/src/Event.php) code.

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

## Delete event with event_name

```php
\tpr\Event::delete(string $event_name);
```

## Remove an item from the event list

```php
\tpr\Event::remove(string $event_name, $index = 0);
```
