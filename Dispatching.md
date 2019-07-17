_Dispatching_ is the process of taking a matched route/rule and invoking its handler. Meraki supports two methods of dispatching: the first, is designed to be used in middleware runners; the second, is designed to be used by a library/framework/user who wants complete control over the dispatching process.

## Middleware-Controlled Dispatching

If the result of a match is successful, then the middleware will call the route/rule handler that matched. However, if the method could not be matched, the dispatcher will throw a `MethodNotMatched` exception. In the case of 404s, the dispatcher will just delegate to the next middleware/request-handler in the stack.

```php
// other routing code here

$middleware = [
    // anonymous class to handle 405s,
    new class() implements Psr\Http\Server\MiddlewareInterface {
	public function process(ServerRequest $request, RequestHandler $handler): Response {
	    try {
		return $handler->handle($request);
	    } catch (Meraki\Route\Exception\MethodNotMatched $e) {
		return new Zend\Diactoros\Response\TextResponse($e->getMessage(), 405, [
                    'Allow' => implode(',', $e->getAllowedMethods())
                ]);
	    }
	}
    },

    new Meraki\Route\Dispatcher($matcher)
];

$defaultHandler = new PageNotFoundHandler();   // Meraki delagates 404s to this handler.
$runner = new Middleware\Runner($middleware, $defaultHandler);
$response = $runner->run($request);

// emit response...
```

## User-Controlled Dispatching

When handling the dispatching process manually, you can just catch the appropriate exceptions to create your own error responses.

```php
// other routing code here

$matchResult = $matcher->match($incomingRequest);
$response = null;

try {
    $response = Meraki\Route\Dispatcher::dispatch($matchResult);
} catch (Meraki\Route\Exception\MethodNotMatched $e) {
    $response = new Zend\Diactoros\Response\TextResponse($e->getMessage(), $e->getCode(), [
        'Allow' => implode(',', $e->getAllowedMethods())
    ]);
} catch (Meraki\Route\Exception\RequestTargetNotMatched $e) {
    $response = new Zend\Diactoros\Response\TextResponse($e->getMessage(), $e->getCode());
} finally {
    $emitter->emit($response);
}
```