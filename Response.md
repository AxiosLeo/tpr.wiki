> Get details from the [\tpr\core\Response](https://github.com/AxiosCros/tpr/blob/master/src/core/Response.php) code.

## Usage

- use response methods in controller

```php
namespace app\index\controller;

use tpr\Controller;

class Index extends Controller
{
    public function index()
    {
        $this->response($result = null, int $status = 200, string $msg = '', array $headers = []);
    }
}
```

- use with container

```php
$response = \tpr\Container::response();
$response->error($code = 500, $msg = 'error');
```
