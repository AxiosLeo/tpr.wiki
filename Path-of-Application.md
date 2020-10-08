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

> You can modify these paths with the \tpr\Path::configate()` method before the application starts.

for example

```php
use tpr\Path;
use tpr\App;

Path::configurate([
    'cache'=> 'ventor/cache'
]);

App::default()->run();
```