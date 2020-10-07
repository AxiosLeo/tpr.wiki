# Path of Application

## Directory structure of the application

```text
root/
├─application/
├─commands/
├─config/
├─langs/
├─runtime/
|   └─cache/
├─public/
├─views/
└─vendor/
```

> You can modify the path to these directories with the `\tpr\Path::configurate()` method before the start of application.

for example

```php
use tpr\Path;
use tpr\App;

Path::configurate([
    'cache'=> 'ventor/cache'
]);

App::default()->run();
```