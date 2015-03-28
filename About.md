## What it is, and what it isn't

Batten is an architectural toolkit, which can be used to to support a MVC framework. Exactly how that framework works, and how simplistic or elaborate it is, is not strictly determined by batten. It provides only some low-level, generic, glue-code aspects of a framework.

It provides various classes, functions, and patterns which facilitate routing, component resolution, modularization, extension, and more. It can be used in a web-server and terminal environment.

The `batten-php` package is the PHP port of the server-side aspects of that toolkit.

Batten is by design, very limited in functionality, because it provides only the base for something else. Its purpose in the overall effort is primarily to define some core API's which external components can use. Take a look at the [batten-stub](https://github.com/mikecaines/batten-stub) project for one example of a framework built upon batten.



