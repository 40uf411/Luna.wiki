# Http \ Request
## Introduction
Controlling the incoming requests is an important job, and to deal with that, Luna creates an instance of `Http\Request` which contains the informations needed to control incoming headers, data ...  
## Instantiation 
To use the `Request` class you need to import it by adding
`Luna\Services\Http\Request;`
and to create an instance you add `Request::intance();`
**notice:** the `instance` method takes a `request method type`  leave it null for auto-detect.
## Usage
### Basic informations
here are some methods to get request informations:
* `method()` returns request method.
* `status()` return the http request status.
* `host()` return the http host name.
* `HTTP_CONNECTION()` return the http connection type.
* `HTTP_ACCEPT()` return the http accepted data types.
* `language()` return the http request language.
* `language_full()` return the http request full language string.
* `PHPSESSID()` return the http request phpsessid cookie.
* `scheme()` return the http request scheme.
* `redirect_url()` return the http redirect URL.
* `query()` return the http request query.
* `slef()`return the http request file.
* `time()`  return the http request time.
* `time_float()` return the http request full time.
* `server_ip` return the server ip
* `client_ip` return the client ip
* `client_browser` returns an array with client browser informations {`userAgent`,  `name` , `version`, `platform`, `pattern`}

### Data usage
to handle data from a `Request` you simply call the method `function valueOf($key, $request_method = null)`, in case `$request_method == null`  the request method will be selected.
Or simply you can get values as if it were an attribute.
examples:
```
# notice: in this example request method is 'post'
$page = $request->valueOf("page","get");
$username = $request->valueOf("username");
# or
$username = $request->username
...
#
```
**notice:** for precise request method data getting you can use the methods `get($key)`, `post($key)` and `file($key)`.
#### file upload
you can easily and directly upload data send with request by using the method `upload($file_name)` 
### Headers
handling incoming request headers is as easy as calling the method `header($name):? String`, this method will return a string containing the header data if it exist, otherwise a null.
example: `$AJAX = $request->header("IS_AJAX");`