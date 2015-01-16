The format of the `zygo.json` config file is as follows. None of the configuration is required except, for obvious reasons, `routes`. The other options have sane defaults.

``` json
{
  "routes": "path to the shared client/server routes.json",
  "clientRoutes": "path to the client-specific routes.json",
  "serverRoutes": "path to the server-specific routes.json",
  "template": "path to the page html template",
  "port": "port that the server runs on by default"
}
```