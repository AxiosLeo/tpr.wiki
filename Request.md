> See the details of [\tpr\core\request\RequestInterface](https://github.com/AxiosCros/tpr/blob/master/src/core/request/RequestInterface.php)

## Usage

- use request methods in controller

```php
namespace app\index\controller;

use tpr\Controller;

class Index extends Controller
{
    public function index()
    {
        $this->request->query();
    }
}
```

- use with container

```php
$request = \tpr\Container::request();
```
