> Get details from the [\tpr\Model](https://github.com/AxiosCros/tpr/blob/master/src/Model.php) code.

## Define

> Provide inheritance to model subclasses

```php
namespace app\index\model;

use tpr\Model;

class CustomModel extends Model
{
    public string $foo = "bar";
    public ?string $optional_property = null;

    // see https://github.com/rakit/validation#custom-validation-message
    protected array $_rules    = [
        'foo' => 'required|lowercase'
    ];

    // see https://github.com/rakit/validation#custom-validation-message
    protected array $_messages = [
        'foo:required' => ''
    ];

    // see https://github.com/rakit/validation#custom-validation-message
    protected array $_alias    = [];
}
```

## Usage

```php
$model = new CustomModel();
$model->unmarshall([
    'foo'       => 'bar',
]); // unmarshall from array

// to string
(string) $model

// serialize
serialize($model)

// unserialize
unserialize($model)

// to array
$model->toArray()

// to JSON
$model->toJson()

// get properties list
$model->properties()

// validate
$model->validate(bool $throw_exception = false)

// use as array
count($model)
isset($model["foo"])
unset($model["foo"])
$model["foo"] = "bar"
$res = $model["foo"]
```