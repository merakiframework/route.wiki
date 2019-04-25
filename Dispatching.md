_Dispatching_ is the process of taking a matched route/rule and calling its handler. Meraki supports two methods of dispatching: the first, is designed to be used in middleware runners; the second, is designed to be used by a library/framework/user who wants complete control over the dispatching process.

## Middleware-Controlled Dispatching

In this context, the dispatcher will create its own error responses (404 and 405) with the correct headers set (Allow) and with a default message body provided. You will need to provide your own response/stream factories.

```php
// other routing code here

$middleware = [
    new Meraki\Route\Dispatcher($matcher, $responseFactory, $streamFactory)
];

$runner = new Middleware\Runner($middleware);
$response = $runner->run($request);

// emit response...
```

## User-Controlled Dispatching

When handling the dispatching process manually, you can just catch the appropriate exceptions to create your own error responses.

```php
// other routing code here

$dispatcher = new Meraki\Route\Dispatcher($matcher);
$response = null;

try {
    $response = $dispatcher->dispatch($request);
} catch (Meraki\Route\Exception\MethodNotMatched $e) {
    $response = new Zend\Diactoros\Response\TextResponse($e->getMessage(), $e->getCode());
    $response = $response->withHeader('Allow', implode(',', $e->getAllowedMethods());
} catch (Meraki\Route\Exception\RequestTargetNotMatched $e) {
    $response = new Zend\Diactoros\Response\TextResponse($e->getMessage(), $e->getCode());
} finally {
    $emitter->emit($response);
}
```