> The `Middleware` can implemented by using the `app_cgi_dispatch` Event.
>
> required TPR >= 5.0.4

# Example

- add Configuration of Event

```php
# The path to the configuration file of `Event` is `Path::config()/events.php`
return [
    'app_cgi_dispatch::\app\common\middleware\Handler::runAppCGIDispatch', // middleware on single request
    'app_begin::\app\common\middleware\Handler::runAppBegin',              // global middleware
];
```

- midlleware handler

```php
namespace app\common\middleware;

use tpr\App;
use tpr\library\Helper;

class Handler
{
    public function runAppBegin(ServerInterface $app)
    {
        // global middleware
    }

    runAppCGIDispatch($module, $controller, $action){
        $class_rule       = '{app_namespace}\\{module}\\middleware\\{controller}';
        $middleware_class = Helper::renderString($class_rule, [
            'app_namespace' => App::drive()->getConfig()->namespace,
            'module'        => $module,
            'controller'    => ucfirst($controller),
        ]);

        if (class_exists($middleware_class)) {
            \call_user_func_array([$middleware_class, $action], []);
        }
    }
}
```
