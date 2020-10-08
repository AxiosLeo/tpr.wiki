> Get details from the [\tpr\Controller](https://github.com/AxiosCros/tpr/blob/master/src/Controller.php) code.

## Usage

> Provide inheritance to controller subclasses

```php
namespace app\index\controller;

use tpr\Controller;

class Index extends Controller
{
    public function index()
    {
        $this->response(["hello, world!"]);
    }
}
```

- return normal reponse

```php
$this->response($result = '', $status = 200, $msg = '', array $headers = []);
```

- return success response

```php
$this->success($data = []);
```

- return error response

```php
$this->error($code = 500, $msg = 'error');
```

- return html content

> more detail in [Views](Views) document

```php
return $this->fetch(string $template = '', array $vars = []);
```

- redirect

```php
$this->redirect(string $destination, bool $permanent = true);
```