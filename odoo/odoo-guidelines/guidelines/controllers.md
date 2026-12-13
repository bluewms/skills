# Controllers

- Routes are methods decorated with `@route` on a `http.Controller` subclass.
  Always re-decorate an **override** with `@route` (an undecorated override
  still works: the framework auto-decorates it and logs a warning). An empty
  `@route()` keeps the parent's arguments and any argument overrides the
  parent's, except `type`, which an override can never change (ignored with
  a warning; loosening `readonly` is likewise reverted).
- Set the right `auth` on each route (`user`, `bearer`, `public`, or `none`):
  a `public` route must not expose internal data or perform privileged writes
  (see the `odoo-security` skill).
- In 19.0, `auth='bearer'` checks API keys with the built-in `rpc` scope.
  A `bearer_scope` keyword does not implement custom scope enforcement there.
  In 20.0, declare `bearer_scope` for bearer routes and check the intended
  scope against the target's API key configuration. Check session fallback
  and record permissions on both versions.
- Both support `http`, `jsonrpc` and `json2`. Use `type='jsonrpc'` for the
  JSON-RPC protocol. The deprecated `json` alias is unnecessary. Keep the
  request and response protocol of existing clients.
