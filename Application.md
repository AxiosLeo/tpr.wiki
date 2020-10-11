# Handler

## Use default server handler

```php
\tpr\App::default();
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

---

# Configuration

> Get details from the [AppModel](https://github.com/AxiosCros/tpr/blob/master/src/models/AppModel.php) code.

## Run application on debug mode

> will cache config&routes data on the debug mode.

```php
\tpr\App::debugMode(true);
```

## Set configuration of application

```php
App::default()
    ->config([
        'namespace' => 'app'
    ]);
```

## Supported options

- name
  - default : `'app'`
  - the name of application.
- namespace
  - default : `'App'`
  - the base namespace of application.
- lang
  - default : `'zh-cn'`
  - the name of default language set.
- cache_time
  - default : `60`
  - global cache time for config&route data.
- default_content_type_cgi
  - default : `'html'`
  - default content-type on cgi mode.
- default_content_type_ajax
  - default : `'json'`
  - default content-type on api request.
- default_content_type_cli
  - default : `'text'`
  - default output format of data on cli mode.
- remove_headers
  - default : `[]` empty array
  - remove some header before send response.
- force_route
  - default : `false`
  - forces use routes for dispatch request.
- controller_rule
  - default : `'{app_namespace}\\{module}\\controller\\{controller}'`
- server_options
  - default : `[]` empty array
  - the configuration of custom server handler.
- response_config
  - default : `[]` empty array
  - the global configuration of response.
  - see detail in [\tpr\models\ResponseModel](https://github.com/AxiosCros/tpr/blob/master/src/models/ResponseModel.php).