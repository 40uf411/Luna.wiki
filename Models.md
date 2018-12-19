# Models
## Introduction

In Luna you can define you data structures as models saved in folder `/app/models/`,
all models should have this shape:
```
<?php  
  
use Luna\Core\Model;  
  
class User extends Model
{  
	/*
	$db_type is optional it referse to the db storage type, it's 'andromeda json' by default, you can change it to mysql.
	*/
  public static $db_type = "json";
    /*
    $table is the database table, by default its the class name.
    */
  public static $table = "User";
  /*
  $primaryKey is by default 'id'.
  */
  public static $primaryKey = "id";
   
   /*
   list of all model attributes.
   */ 
  protected static $attributes = [];  
  /*
  list of public attributes default values
  */
  protected static $default = [];  
  /*
  list of hidden attributes (private), that will not be showed or exposed.
  */
  protected static $hidden = [];  
  
  public function __construct()  
	{  
	  parent::__construct();
	}
``` 
## Class methods
Luna model contain a couple of static methods meant to help you built your application faster.
here are some of this methods:

 - `all` methods return an array containing all the class instances saved in the database, example: `$users = Users::all();`
 - `find`method searches for an instance with the same `$primaryKey` defined in the class (it's `id` if not modified), it returns the instance if it exists, example: `$user = Users::find(5)` .
## Object methods
Luna model also provides some methods for objects manipulation
### Creating an instance 
To create an object you can simply call the constructor, or use the static method `find`.
**notice:** before creating any instance Luna model and your model must be well configured, you can configure Luna model by establishing a connection to th db, same goes for your costume model. 
### Sets & Gets
Luna allows the set and get freely when it comes to public attributes defined in the static attribute `self::$attributes` .
example:  
```
# set methods
// both are accepted and de the same thing.
$user->name = "Alex";
$user->set("name","Alex");

# get methods
// both are accepted and de the same thing.
$name = $user->name;
$name = $user->get("name");
```
  **notice:** in case of getting a hidden attribute or an attribute that does not exist a `null` will be returned, and a setting action will only be effected to predefined attributes only (`hidden` attributes are included).
### Update, save and delete
Updating and saving is done with the same method `save`,
and to delete an object from the database you can simply call the `delete` method.
example:
 ```
 $user = Users::find(5);
 $user->name = "Alex";
 $user->pass = "****";
 $user->save();
 
 # the delete part
 $user->delete();
 
 # as simple as that!
``` 
