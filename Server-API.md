Create a new zygo-server instance by passing it the path to your `zygo.json` config file, and then initialising it. Note that the `zygo.initialise()` function returns a promise, resolving when it is finished.
```javascript
import Zygo from 'zygo-server';

let zygo = new Zygo('zygo.json');
zygo.initialise()
  .then( ... );
```

After initialisation, the following methods are exposed by the zygo-server instance:

* `zygo.createServer()`  
Creates and returns an express server listening on `config.port` if it is defined, else port 8080. Requests to the server are parsed and forwarded to `zygo.route()`.

* `zygo.route('route/path', headers, requestMethod)`  
Matches the given path against the routes specified in the `zygo.json`. If there is no match, the router falls back to the `default` route. The matched route's handlers are then run and the resolved component rendered onto the `config.template` if it was specified, else a default standard template.  
The function resolves to the rendered html.