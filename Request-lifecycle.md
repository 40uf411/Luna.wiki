# **Request life-cycle**

## Overview

### First Things

The entry point for all requests to a Luna application is the  `public/index.php`  file. All requests are directed to this file by your web server (Apache) configuration. The  `index.php`  file doesn't contain much code. Rather, it is a starting point for loading the rest of the framework.
The `index.php` file loads Luna core, initialize it, and launch the framework.
Luna core is written in `/src/core/Luna.php`, 
`Luna.php` does the following in this order:

 1. set the framework global constants.
 2. load built-in classes, functions, services and the vendor autoload.
 3. execute the Schedule codes.
 4. treat and set the url/command.
 5. create `Request` and `Response` instances.
 6. choose the best route/command to be executed.
 7. run the execution.
 8. send the headers and cookies.
 9. send the output result.

### Important points
the  built in `Router` takes care of choosing the best route to take if ever exist, having in mind the configured conditions and middlewares, while the built in `Console` treats the command coming from terminal.

### Graphical illustration
```mermaid
graph LR
A[Index.php] --> B{Luna.php}
B --> S((Scheduler))
B -- url --> C(Router)
C -- route --> D(middleware)
D  --> R(Route)
D --> E(Error)
R -- route output --> B
B -- command --> CLI(CLI)
CLI --> E
CLI  --> COM(Command)
COM -- command output --> B
B -- Cookies --> U{user}
B -- Output --> U{user}
B -- Headers --> U{user}
```