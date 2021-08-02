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
### Properties:
This guide intentionally avoids any recommendation regarding the use of $StudlyCaps, $camelCase, or $under_score property names. Whatever naming convention is used SHOULD be applied consistently within a reasonable scope. That scope may be vendor-level, package-level, class-level, or method-level.<br/>

### Namespace and Class Names:
Namespaces and classes MUST follow an "autoloading" PSR: [PSR-0, PSR-4]. This means each class is in a file by itself and is in a namespace of at least one level: a top-level vendor name. Class names MUST be declared in StudlyCaps. Code written for PHP 5.3 and after MUST use formal namespaces.<br/>
#### Example:(PHP 5.3 and later:)
`<?php`<br>

namespace Vendor\Model;<br>
class Foo<br>
{<br>
}<br>

`?>`
### Exception Names:
Proper exception code should include:<br>
try - A function using an exception should be in a "try" block. If the exception does not trigger, the code will continue as normal. However if the exception triggers, an exception is "thrown"<br>
throw - This is how you trigger an exception. Each "throw" must have at least one "catch"<br>
catch - A "catch" block retrieves an exception and creates an object containing the exception information<br>
#### Example:(PHP 5.3 and later:)
`<?php`<br>

//create function with an exception<br>
function checkNum($number) {<br>
  if($number>1) {<br>
    throw new Exception("Value must be 1 or below");<br>
  }<br>
  return true;<br>
}<br>

//trigger exception in a "try" block<br>
try {<br>
  checkNum(2);<br>
  //If the exception is thrown, this text will not be shown<br>
  echo 'If you see this, the number is 1 or below';<br>
}<br>

//catch exception<br>
catch(Exception $e) {<br>
  echo 'Message: ' .$e->getMessage();<br>
}<br>

`?>`
### Indentation:
Indentation should always reflect logical structure. Use real tabs and not spaces, as this allows the most flexibility across clients.
#### Example:
[tab]$foo   = 'somevalue';<br>
[tab]$foo2  = 'somevalue2';<br>
//For associative arrays, each item should start on a new line when the array contains more than one item:
$query = new WP_Query( array( 'ID' => 123 ) );<br>
