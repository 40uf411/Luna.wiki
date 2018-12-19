# Views
## Introduction
View are considered a server and their mechanism and rendering system is hosted in `/src/services/View`.
to show a view in Luna there is many methods that you can use.

## Usage
First method of showing a view is by effect a view to a certain url route, example: `Router::home()->view("Home",/*engine*/ "Twing*/);`
or you  can use the view facade:
```
$v = new View("Twing");
// assigning a data value
$v->assign("name","Alex");
$v->assign("age","20");
// rendering a view
echo $v->render("profile");
```
or you can use the built-in function `view`
`function view($name, $data= null, $engine = "twing", $config = null)`
example: 
```
$v = view("profile", ["name"=>"Alex","age"=>20]);
```
**notice:** Luna by default support many famous template engine such as `Twing` (set as default), `smarty` and `plates`.
Engines configurations are saved in `/config/services/views.config.php`.
