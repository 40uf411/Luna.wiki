# Validator
## Introduction
to use Luna validator you simply import it 
`import Luna\Core\Validator`
then call the facade function "make" example:  
`v = validator::make();`

## Initializing the validator:  
to initialize  you only have to call the function 'init' example:  
`v->init();`  
notice: this is optional in the first use since it has already been initialized.  
**notice:** the validator is initialized by default when making a new validator.
## select validation subject:  
we first start by selecting the data:  
if the data is an array you use the function 'from' example:  
`$v->from($_POST)->..... `  or `$v->from([...])`
and to select which key to validate you use the functions 'check' and 'and' example:  
`$v->from($_POST)->check('id')...->and('email')...->and('password')->.....  `
otherwise if you are not validating an array you call the function 'validate' example:  
`$this->validate($user)->....  `
**notice:** when validating a single value and not an array using the 'check' and 'and' functions will throw an error.
## validation functions:  

*      require ( ...value )  
*      minLength (int value, array $options = [] )  
*      maxLength (int value, array $options = [] )  
*      equals (mixed value, array $options = [] )  
*      notEquals (mixed value, array $options = [] )  
*      biggerThan  (int value, array $options = [] )  
*      biggerOrEquals (int value, array $options = [] )  
*      smallerThan (int value, array $options = [] )  
*      smallerOrEquals (int value, array $options = [] )  
*      between ( array $options = []  values... )  
*      notBetween ( array $options = []  values... )  
*      in ( array $options = []  values... )  
*      notIn ( array $options = []  values... )  
*      matches (regular_expression, array $options = [] )  
*      doesNotMatch (regular_expression, array $options = [] )  
*     is ( type_name , array $options = [] ) // uses the function 'is()' written in file /src/helpers/functions.php  
*      isNot ( type_name , array $options = [] ) // uses the function 'is()' written in file /src/helpers/functions.php  
*      verify ( callable function , array $options = [] )  
**notice:** the options variable can take two optional keys: "warning": to switch take the test as a warning and not an error, meaning if the test fails the validation will not be considered as full fail,  "error_message": takes a string to override the default error message.  
## validation result:  
to get the result you use    
*     $v() or $v->ok or $v->ok() return true if the validation is done successfully.  
*     $v->failed or $v->failed() return true if the validation has failed.  
*     $v->errors or $v->errors() return an array of the errors. 
*     $v->warnings or $v->errors() return an array of the warnings.  
*     $v->valid_keys or $v->valid_keys() return an array of the valid keys.  
*     $v->invalid_keys or $v->invalid_keys() return an array of the invalid keys.

## usage example:  
```
	$v = Validator::make();  
	$v ->from(["username" => "Ali", "password" => "hello123", "age" => 18, "email" => "ali@email.com", "gender" => "male"]) // or in case of forms $v ->from($_POST)  
		->require("username", "password", "age", "email", "gender")  
		->check("username")->minLength(8)  
		->and("password")->minLength(8)->notIn("pass", "password", "admin", "admin123")->matches("[a-zA-Z0-9]*")  
		->and("age")->between(18,70)  
		->and("email")->is("email")  
		->and("gender")->in("male", "female", "other")  
		->and("password")->verify(function($pass, $data){ // testing if a certain user exists in the database, note that you can do the same thing by checking on the username...  
											$username = $data['username']; // the data variable is the array passed in the function 'from'
											...
											$results = $db->query("select * from users where username = $username and password = $pass")->fetchAll();
											...
											return count($results) > 0;
											# or
											return [
												"status" => count($results) > 0,
												"error_message" => "Sorry! username or password is wrong!" // the error message will only be added if the status equals false
											];
		if( $v->ok )
			echo "hello $username! i hope you are having a great day!".
		else
			echo "Opps! there something went wrong!";
			foreach( error in $v->errors )
				echo $error;  
```