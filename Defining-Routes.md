Meraki is very flexible in the way your framework can collect and store routes. There are two classes responsible for these duties: the `Meraki\Route\Collection` class and the `Meraki\Route\Collector` interface.

## Storing Route Rules

The `Collection` class is responsible for the storing of route rules.

```php
$rules = new Meraki\Route\Collection();

$rules->add(new Meraki\Route\Rule('GET', '/', $handler))->name('homepage')->accept('text/html', 'application/json');
```

As seen from the example above, adding a rule returns the added rule for method chaining.

## Collecting Route Rules

Collecting is the process of *finding* rules for storage, and eventual use by the route framework. Meraki comes with a default implementation of the `Collector` interface by default. This is the `Meraki\Route\Mapper` class and will be suffice for most use cases.

### The default implementation

As stated before, the `Mapper` class is the default collector that ships with Meraki. You can use it like so:

```php
$map = new Meraki\Route\Mapper();

$map->get('/', ViewHomePageAction::class)->name('homepage);

$map->group('/users', function () {
    $this->map('', ViewAllUsersAction::class)->name('users.view_all')->accept('application/json');           // responds to a 'GET /users' request
    $this->map('/:id', ViewSingleUserAction::class)->name('users.view_single')->accept('application/json');  // responds to a 'GET /users/456' request
});
```

Using the `Mapper` class works the same as most other routing frameworks.

### Custom collector implementations

The real power of Meraki 'route' component comes in the form of the `Collector` interface. By implementing this interface, you can choose how you want to store the route rules in your own application or library. Let's say you want to store your route rules in a php file instead. First create your implementation:

```php
<?php
declare(strict_types=1);

namespace MyApp\Library;

final class PHPRuleCollector implements \Meraki\Route\Collector
{
    private $fileLoader;
    private $phpRuleFileParser

    public function __construct(FileLoader $fileLoader, PHPRuleFileParser $phpRuleFileParser)
    {
        $this->fileLoader = $fileLoader;
        $this->phpRuleFileParser = $phpRuleFileParser;
    }

    public function getCollection(): \Meraki\Route\Collection
    {
        $file = $this->fileLoader->load();
        $rules = $this->phpRuleFileParser->parseFile($file)
        $collection = new \Meraki\Route\Collection();

        foreach ($rules as $rule) {
            $collection->add($rule);
        }

        return $collection;
    }
}
```
