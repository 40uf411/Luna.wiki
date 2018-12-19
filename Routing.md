# **Routing**
## Overview
Luna define a route with a name, a url, url patterns, middlewares, action to be done (controller method, controller, callable function, view or redirection to an other url).
Luna keeps the routes configurations in `/config/services/routes.config.php`.
## Setting Application Routes
Setting application routes means setting the application architecture.
### Home url
First thing you do is setting the home route by
`Router::home('Main@index');`
this will call the function `index` in controller `Main`
**Notice:** that callback methods can take many forms, here are most of them:
 - Controller invoke function: `Router::home('Controller');` //calling the invoke method
 - Controller method : `Router::home('Controller@Method');`
 - Callable function: `Router::home( function($data){} );`
 - View: `Router::home()->view('View', /* template engine */ 'twing');`
### Http methods
Luna by default support most HTTP methods, and here is some examples of how to use them:
 - GET : `Router::get('url', 'callback');`
 - POST : `Router::get('url', 'callback');`
 - DELETE : `Router::get('url', 'callback');`
 - UPDATE : `Router::get('url', 'callback');`
 - Redirect : `Router::redirect('url', 'distination_url', /* time */ 0);`
 - All HTTP methods : `Router::any('url', 'callback');`
 - Select specific HTTP methods: `Router::match(array $methods, 'url', 'callback');` 
 
**Notice:** all callback methods specified previously in `Home url` are valid here too.
### Dynamic route URL
in certain cases you might want to set the same callback for many urls that shares the same pattern, example: `/profile/1`and `/profile/15` or `/web/eng/` and `/web/fr/` ...
in order to do that, Luna provides you with  a built-in dynamic url parser, and to inform Luna that this part is dynamic you must put dollar sign `$` before the part,
from the previous example:
 - `/profile/${int}id/...`
 - `/web/$lang/...`
 
**notice:** you can set more than one dynamic part in your url as long as the first part stays static.
**notice:** static routes are more prioritized than the once that have dynamic parts in their url.
#### Patterns
Luna Router allows you to set patterns for your dynamic routes, here is how:
```
Router::get('/items/$elements_number/$page_number/$browser')
->pattern([
	"elements_number" => "[0-15]",
	"page_number" => "[0-9]*",
	"browser" => "[chrome|firefow|safary|ie]",
]);
```
**notice:** you can see that the pattern method takes an array were each key of it refers to a dynamic part, and the values are regular expressions.
**notice** if your pattern is simply an integer or a float you can directly add the wildcards `$(int)`, `$(float)` as if you are casting to the value.
example: `/profile/$(int)id`, `/item/$(float)price`.