## General Approach

* Avoid boilerplate and scaffolding code. Instead follow defined patterns at runtime.
* Heavy usage of OOP concepts such as inheritance, namespaces, interfaces, reflection, and late static binding.
* "Hook" methods. There are many methods which are called during operation, which are responsible for "pulling together" resources, content, or configuration. How that is achieved can be customized by simply overriding the method.
* Some class names follow patterns. Some of them might get pretty long.
* Modularity is provided at multiple levels. These include hulls, apps, modules, and plugins.
* Extensibility is provided at multiple levels. These include using hulls, extending component classes, overriding methods, and using events.
* Vendor neutral. Things should be generic enough so that you can use any OS, web server, etc. that you want.

## Models, Views, and Controllers (MVC)

Generally speaking, [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) is a design pattern where the data, presentation, and behaviour of an application are divided into separate components. 

Batten uses a flavour of MVC. What responsibilities each component has, can be customized, but some notable aspects of how MVC is implemented in batten are:
 
* Models, views, and controllers can have plugins, which provide additional features.
* Views can [[hint input|Hinting Input]] to controllers.
* You can create a view for anything, and you can request a particular view during any request.
* Controllers are definitely in charge. They are usually responsible for loading and saving information, validating input, routing, etc.

## Component Resolution

* Component resolution refers to how, for example, the system decides which View class to use for a particular module. It is a very dynamic process. 
* For example, if your app defines a plugin at the base level, any particular module can extend the components of that plugin, and it will be integrated automatically.
* Components fall back to lower level implementations. If your module doesn't provide a view, the app's base view will be used. If your app doesn't provide a view, the hull's view will be used, etc. This enables a great deal of code reuse.
* A customizable [[Module Chain]] defines the path that component resolution takes.

Check out [[Component Resolution]] for more information.

## Hulls

* Hulls are external packages, which you can swap in to your app, to use as a base. They let you form micro-frameworks to fit specific types of apps. 
* You can also use an external package as a secondary hull, which will be integrated during component resolution.

Check out [[Hulls]] for more information.

## Plugins

* Plugins enable granular reuse of code.
* Plugins can extend module features, and modules can extend plugin features.
* Plugins can communicate with modules (and other plugins) via the event system. 
* It's possible to have an app be comprised almost entirely of plugins for maximum code reuse.

Check out [[Plugins]] for more information.

## Events

* When everything is extensible, the call stack/order can start to get complex. The event system simplifies things a great deal.
* Traits are provided so that any class can be easily used as an [[event target]].
* Some basic events are included to handle common use cases.
* Common use cases for events are to let plugins generate additional UI, or load additional information.
* You can dispatch an event anywhere, for any purpose.

Check out [[Events]] for more information.

## Options

Options let you associate simple scalar values with a key. MVC components and other things can have options. They are used to store data that is more associated with configuration, than runtime data. 

## The Environment

* Every app explicitly defines an `Environment` class. 
* It is an abstract class which represents the global environment. It's similar to `System` in Java. It provides access to a standard logger, etc.
* All components have access to this class in a static context.

Check out [[The Environment]] for more information.

## Logging

The environment provides access to a logger with familiar methods for error, warning, debug, etc. messages.

## Booting

* Booting is the process by which the initial HTTP request comes in to the web server, and it gets translated into the initial request to your app.
* Re-booting is possible. A common use case for this is to handle an exception. It lets you "start over" and have a specialized error handling module process the request from scratch, all during the same request.

Check out [[Booting]] for more information.

## Routing

* Routing is very flexible (and abstract!) within batten. Because batten works in different contexts (web and terminal), it's best to tackle one at a time.
* A common approach in a web app, is to route a request to a URL directory path to a template, loading page-specific information along the way.
* In a terminal app, you often route a --module=foobar command line argument to execute a script to do the "foobar" task.

Check out [[Routing]] for more information.

## Directory Structures

There are 3 main types of directory structures to be familiar with. These are the *project*, *app*, and *module* directories.

The *project* directory is the top-level directory, and is primarily for packaging everything together. It contains one or more apps, a copy of [[batten-php]], and is a place to store logs, configuration files, and any other supporting items you need. Usually the project directory is what you would map to a git repository.

An *app* directory provides a top-level *environment*, and is considered either a web or terminal app. It's common for a project to contain both a terminal and web app. Sometimes your project might even contain two web apps, one for the front-end website, and one for the back-end admin area.

A *module* directory contains components which provide the functionality and displays, for a particular page, screen, script, etc. In a web app, you can think of a module as providing a template for a type of page, such as a search page or home page. In a terminal app, you can think of a module as a single script, such as a "rebuild the search index" script.

Check out [[Directory Structures]] for more information.
