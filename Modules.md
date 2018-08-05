This is a list of small production ready modules that do one thing well for web servers.	
 # Modules	
  - **[Routers](#routers)** - routes HTTP traffic to different handlers	
 - **[Request modules](#request)** - modules that do stuff with `req`	
 - **[Response modules](#response)** - modules that do stuff with `res`	
 - **[Route handlers](#route)** - modules that are route handlers, like static servers	
 - **[Templates](#templates)** - minimalist templating systems	
 - **[Validators](#validators)** - modules that do HTTP body validation	
 - **[Sessions](#sessions)** - modules that associate sessions with a request	
 - **[Modules](#modules-1)** - general modules for web servers.	
 <a name="routers"></a>	
## Routers	
 ### [routes](https://github.com/aaronblohowiak/routes.js)	
 `routes` is the express.js router broken out into a standalone module. You can add route handlers and you	
can match an url on the router to get the right route handler	
 ### [routes-router](https://github.com/Raynos/routes-router)	
 `routes-router` uses `routes` but creates a `function handler(req, res) {}` function that you can plug into	
your http server. It handles error handling (optionally with domains) & 404's for you by default. This is 	
for convenience. It's recommended you read the source code and write your own server request handler	
in your application.	
 ### [mapleTree](https://github.com/saambarati/mapleTree)	
 An alternative router that is tree based and might be more efficient. It's also more flexible in how it 	
finds the correct route handler for any given url.	
 ### [http-methods](https://github.com/Raynos/http-methods)	
 `http-methods` is like a router but instead of routing on `req.url` it routes on the `req.method`. You	
can easily create a single route handler that dispatches to different functions based on method.	
 ### [egress](https://github.com/isaacbw/node-egress)	
 A "pragmatic router," `egress` is uniquely designed for tree-like routing tables. It can be used on its own or as Connect middleware. 	
 <a name="request"></a>	
## Request modules	
 ### [body](https://github.com/Raynos/body)	
 A set of asynchronous functions that parses the body of out of a `req`. It can also parse form encoded & 	
json encoded bodies. `body` will limit the amount of body parsing to 1MB by default to prevent buffer	
overflows.	
 ### [raw-body](https://github.com/stream-utils/raw-body)	
 `raw-body` will parse the body of a readable stream as a `Buffer`. It has a limiting mechanism to limit	
the size of the body to prevent buffer overflows.	
 ### [cookies](https://github.com/jed/cookies) and [keygrip](https://github.com/jed/keygrip)	
 Read the cookies out of a `req`. Also has functionality to set cookies on the `res`. 	
Use cookies with keygrip for signing cookies using rotated credentials.	
 <a name="response"></a>	
## Response modules	
 ### [send-data](https://github.com/Raynos/send-data)	
 Send different types of resources to the client, like json or error or html. This module will set the	
headers properly on your behalf.	
 ### [redirecter](https://github.com/Raynos/redirecter)	
 Sends a proper HTTP redirect response to a `res`. 	
 ### [serve-favicon](https://github.com/expressjs/serve-favicon)	
 Favicon serving middleware.	
 ### [serve-file-download](https://github.com/ghostsnstuff/serve-file-download)	
 Sets appropriate content-disposition header and pipes data to `res`.	
 <a name="route"></a>	
## Route handlers	
 ### [st](https://github.com/isaacs/st)	
 `st` is a static file handler. It's efficient and handles cache headers properly.	
 ### [serve-browserify](https://github.com/Raynos/serve-browserify)	
 `serve-browserify` is like a static file handler for javascript files but will browserify those files	
transparently on the fly. Optionally handles caching & gzipping.	
 ### [npm-less](https://github.com/Raynos/npm-less)	
 `npm-less` is like a static file handler for css files but will compile LESS files transparently on	
the fly. Optionally handles caching & gzipping.	
 	
### [filed](https://github.com/mikeal/filed)	
 `filed` is a streaming file handler. This allows you to serve streaming files with the correct HTTP	
headers without caching the files in memory.	
 ### [request](https://github.com/mikeal/request)	
 `request` allows you to make HTTP client requests to other servers. You can use `request` in your web	
server to forward a HTTP response from a 3rd party server to your `res`	
 <a name="templates"></a>	
## Templates	
 ### [hyperscript](https://github.com/dominictarr/hyperscript)	
 `hyperscript` is an easy way to create templates in javascript. This allows you to use `require` for	
template inheritance and functions for template re-use. It's the simplest templating system that works	
as it's pure javascript.	
 ### [consolidate.js](https://github.com/visionmedia/consolidate.js/)	
 `consolidate` is a large wrapper around many popular templating languages that exposes the same API	
for each templating language.	
 <a name="validators"></a>	
## Validators	
 ### [validate-form](https://github.com/raynos/validate-form)	
 `validate-form` is a validation library that you can use to define a schema (a function) to validate 	
arbitrary objects. `validate-form` is recursively made up of small functions so its really easy to	
add new validation logic.	
 ### [joi](https://github.com/spumko/joi)	
 `joi` is another validation library. It allows you to define complex schemas using a chaining syntax.	
 ### [is-my-json-valid](https://github.com/mafintosh/is-my-json-valid)	
 `is-my-json-valid` is a [JSONSchema](http://json-schema.org/) validator	
that uses code generation to be extremely fast.	
 <a name="sessions"></a>	
## Sessions	
 ### [redsess](https://github.com/isaacs/redsess)	
 `redsess` is a redis backed session library. It creates an asynchronous session interface based upon	
a `req`/`res` pair. It will handle managing your session id & cookies for you.	
 ### [level-session](https://github.com/rvagg/level-session)	
 `level-session` is a levelDB backed session library. It creates an asynchronous session interface 	
based upon a `req`/`res` pair. It will handle managing your session id & cookies for you.	
 ### [generic-session](https://github.com/rvagg/node-generic-session)	
 `generic-session` is like `redsess` & `level-session` but has a `MemoryStore` interface for storing 	
sessions in memory. This is great for tests.	
 ### [pwd](https://npmjs.org/package/pwd)	
 `pwd` is a module for hashing a password. The first hash will generate a salt for it. You can then verify	
the password a second time with the salt to check hashes. This is great for a `/login` & `/signup` flow.	
 <a name="modules"></a>	
## Modules	
 ### [config-chain](https://github.com/dominictarr/config-chain)	
 `config-chain` makes it easy to load configuration from anywhere. This is a great way of setting up	
a cascading config system for your production web server.	
 ### [static-config](https://github.com/Raynos/static-config)	
 `static-config` is a config loader for static application configuration. 	
It has an accessible api to set up a rigid cascading config loader that	
can be modified to sanely integrate with tests.	
 ### [error](https://github.com/Raynos/error)	
 `error` makes it easy to create re-usable errors that contain meta information about what went wrong.	
 ### [bole](https://github.com/rvagg/bole)	
 `bole` is a tiny flexible JSON logger that outputs [ndjson](http://ndjson.org/).