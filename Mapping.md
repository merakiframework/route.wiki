Mapping, more commonly known as 'routing', is the process of defining routes your application can handle. The `Meraki\Route\Mapper` class is an abstraction that hides the complexity of creating `Meraki\Route\Rule` objects.

```php
$map = new Meraki\Route\Mapper();

$routeCreated = $map->get('/say-hello', new SayHelloHandler());

var_dump($routeCreated instanceof Meraki\Route\Rule);   // dumps `(bool) true`
```

## API

The `Mapper` supports the following methods:

 - `get(string $pattern, Psr\Http\Server\RequestHandlerInterface $handler): Meraki\Route\Rule;`
 - `put(string $pattern, Psr\Http\Server\RequestHandlerInterface $handler): Meraki\Route\Rule;`
 - `post(string $pattern, Psr\Http\Server\RequestHandlerInterface $handler): Meraki\Route\Rule;`
 - `delete(string $pattern, Psr\Http\Server\RequestHandlerInterface $handler): Meraki\Route\Rule;`
 - `patch(string $pattern, Psr\Http\Server\RequestHandlerInterface $handler): Meraki\Route\Rule;`
 - `options(string $pattern, Psr\Http\Server\RequestHandlerInterface $handler): Meraki\Route\Rule;`
 - `head(string $pattern, Psr\Http\Server\RequestHandlerInterface $handler): Meraki\Route\Rule;`
 - `group(string $prefix, Closure $grouper): void`
 - `map(string $method, string $pattern, Psr\Http\Server\RequestHandlerInterface $handler): Meraki\Route\Rule`

All methods except the `group()` method will return the rule that was created and added. This allows for use of the fluent interface provided by the route rule object:

```php
$map->get('say-hello/:name', new SayHelloHandler())
    ->name('say-hello')
    ->accept('text/html')
    ->accept('application/json')
    ->accept('text/plain')
    ->constrain('name', Meraki\Route\Constraint::alpha());
```

## Grouping

Grouping allows you to define a common prefix for related routes:

```php
$map->group('/users', function () {
    $this->get('/', new ShowAllUsers());

    $this->get('/:id' new ShowUserById())
        ->constrain('id', Meraki\Route\Constraint::digit());

    $this->get('/:username' new ShowUserByUsername())
        ->constrain('username', Meraki\Route\Constraint::alphaNumeric());

    $this->post('/', new CreateUser());
});
```

This will create and add 4 route rules that will respond to the following requests:

 - GET /users
 - GET /users/:id
 - GET /users/:username
 - POST /users