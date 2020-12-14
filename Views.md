
> TPR Framework use [Twig](https://github.com/twigphp/Twig) for template engine

## Usage

```php
namespace app\index\controller;

use tpr\Controller;

class Index extends Controller
{
    public function index()
    {
        return $this->fetch();
    }
}
```

- Custom the path of HTML template file

```php
$this->fetch('a:b:c'); // the path of template view file is `Path::views()/a/b/c.html`
```

- Custom the extension of template file

> by [configuration of application](App-Configuration)

```php
App::default()->config([
  'template_file_ext' => 'twig'
]);
```

- Assign arguments

```php
$this->fetch('', [
    'arg_name' => '<arg_value>'
])

// or use assign method
$this->assign('arg_name', '<arg_value>');
```

- Custom Twig template function

```php
$this->addTemplateFunc('function-name', function($arg0, $arg1, ...){
  return 'some value';
});

// or

$function = function($arg0, $arg1, ...){
  return 'some value';
}

$this->addTemplateFunc('function-name', $function);
```

- Custom Twig template engine

```php
$twig = \tpr\Container::template();

// use $twig to do something
```