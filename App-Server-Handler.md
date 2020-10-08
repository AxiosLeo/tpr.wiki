## Use default server handler

```php
tpr\App::default();
```

## Use workerman server handler

> Need install [tpr-workerman](https://github.com/AxiosCros/tpr-workerman) library.

```bash
composer require axios/tpr-workerman
```

> write follow code in the entry of program. `public/index.php` for example

```php
\tpr\App::registerServer('workerman', \tpr\server\WorkermanServer::class);

// start application
\tpr\App::drive('workerman')->run();
// or
\tpr\App::workerman()->run();
```

## register some other custom server handlers

```php
use tpr\App;

\tpr\App::registerServer('custom-server-name', CustomServerHandlerClassName::class)
```