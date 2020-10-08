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


## Configuration

- Example

```php
\tpr\App::default()->config([
    'response_config' => [
        // for template of views
        'template_file_ext' => 'html',

        // for JSON&JSONP
        'json_options'      => JSON_UNESCAPED_UNICODE,
        'jsonp_handler'     => 'jsonpReturn', // jsonpReturn({<json-string>})

        // for XML
        'root_node' => 'data',  // <data></data>
        'root_attr' => [],      // <data attrs></data>
        'item_node' => 'item',  // <data><item></item></data>
        'item_key'  => 'id',    // <data><item id=""></item></data>
        'encoding'  => 'utf-8',
    ]
]);
```
