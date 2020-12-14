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

> You can modify these paths with the \tpr\Path:: configurate()` method before the application starts.

for example

```php
use tpr\Path;
use tpr\App;

Path::configurate([
    'cache'=> 'ventor/cache'
]);

App::default()->run();
```

## Get paths

```php
use tpr\Path;

Path::framework();
Path::root();
Path::app();
Path::command();
Path::config();
Path::runtime();
Path::cache();
Path::vendor();
Path::index();  // public/
Path::views();
Path::langs();
```

## Helper methods

- join

```php
Path::join('/a/', 'b/c');              // /a/b/c
Path::join('/a/', './', 'b/c', '../'); // /a/b
Path::join('a/', 'b/c', 'd.php');      // a/b/c/d.php
```