Handlers are the data buses for zygo. A handler module must export a `handler` function that takes in the global [context](https://github.com/zygo-io/zygo-server/wiki/Context) object as a parameter. The handler should mutate context with the data needed by its associated component.

Handler modules may also export both a `serialize` and `deserialize` function. Like the `handler` function, these take in the context object and mutate it. `serialize` is called by the zygo server before the context is pushed to the client. `deserialize` is then called by the client. This allows you to pass custom objects between the client and server as your data stores, as zygo pushes the context between them as JSON.

To behave correctly, handlers should _only_ serialize data that they populate the context with themselves. An example handler:

```javascript
import Store from './my-store';

//Populate context
export function handler(context) {
  context.store = new Store( ... );
}

//Optionally dehydrate context
export function serialize(context) {
  context.store = context.store.getData();
}

//Optionally rehydrate context
export function rehydrate(context) {
  context.store = new Store(context.store);
}
```