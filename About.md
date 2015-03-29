## What it is, and what it isn't

Batten is an architectural toolkit, which can be used to to support a MVC framework. Exactly how that framework works, and how simplistic or elaborate it is, is not strictly determined by batten. It provides only some low-level, generic, glue-code aspects of a framework.

It provides various classes, functions, and patterns which facilitate routing, component resolution, modularization, extension, and more. It can be used in a web-server and terminal environment. It is primarily geared towards web sites/apps and the terminal scripts which support those sites.

The `batten-php` package is the PHP port of the server-side aspects of that toolkit. 

Batten is by design, very limited in functionality, because it provides only the base for something else. Its purpose in the overall effort is primarily to define some core API's which external components can use. Take a look at the [batten-stub](https://github.com/mikecaines/batten-stub) project for one example of a framework built upon batten.

## Why you would want to use it

If you're like most developers, you will eventually gather a collection of utilities and conventions, which you find helpful when developing your projects. Batten can help you form a reliable base around that collection.

If you build a wide variety of web applications, both in complexity and style, you might sometimes find most frameworks too specific or too elaborate for your tastes. One project is a 5-page brochure website where you just need simple URL routing, and another is a heavy-duty, data-driven, sales portal and administration interface spread over 25 separate web sites. 

What subset of functionality do they actually have in common? How do you mix and match features, avoid bloat, and keep things simple? You might find batten helpful in that effort. It helps you define and integrate collections of features, providing you with a framework particularly suited to your app's requirements.

## Key Concepts

Ok, Enough with the mumbo-jumbo, how does batten *actually* work? Give me details already!

Lets get into the [[Key Concepts]].