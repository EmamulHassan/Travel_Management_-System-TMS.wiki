# Coding Standards: (PHP)

### Naming Conventions:

### PHP TAG:
To write PHP code, we need both, opening and closing tags, which are `<?php` and `?>` which determines PHP to start and stop interpreting the code between them.

### Variable Name:
Variables in PHP are represented by a dollar sign followed by the name of the variable. The variable name is case-sensitive.
#### Example: 
`<?php`<br>

$var = 'CSE';<br>
$Var = 'EEE';<br>
echo "$var, $Var";      // outputs "CSE, EEE"<br>
$4site = 'not yet';     // invalid; starts with a number<br>
$_4site = 'not yet';    // valid; starts with an underscore<br>
$täyte = 'mansikka';    // valid; 'ä' is (Extended) ASCII 228.<br>

`?>`

### Constants Name:
A constant is an identifier (name) for a simple value. As the name suggests, that value cannot change during the execution of the script (except for magic constants, which aren't actually constants). Constants are case-sensitive. By convention, constant identifiers are always uppercase or uppercase with underscore separators. <br>
#### Examples
`<?php`<br>

// Valid constant names<br>
define("FOO",     "something");<br>
define("FOO2",    "something else");<br>
define("FOO_BAR", "something more");<br>

// Invalid constant names<br>
define("2FOO",    "something");<br>

// This is valid, but should be avoided:<br>
// PHP may one day provide a magical constant<br>
// that will break your script<br>
define("__FOO__", "something"); <br>

`?>`

### Method Name:
Method names MUST be declared in camelCase()  <br/>
#### Example: 
`<?php`<br>
function writeMsg() { <br>
  echo "Hello world!"; <br>
} <br>
writeMsg(); // call the function<br>
`?>`
### Package and Module Names:
Package or module name should in lower case and short. For multiple word variable the should in **“lower_case_with_underscores”**. <br/>

### Class Name:
 Class names should normally use the **Pascal Casing** convention.<br/>
#### Example:
class MyClass:<br/>
….x = 5

### Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

### Indentation:
Use 4 spaces per indentation level.
#### Example:
if (this_is_one_thing and <br/>
….that_is_another_thing): <br/>
….do_something() <br/>