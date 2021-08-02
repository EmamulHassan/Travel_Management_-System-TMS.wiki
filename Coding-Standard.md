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
Class constants MUST be declared in all upper case with underscore separators. <br>
#### Examples
`<?php`<br>

namespace Vendor\Model;<br>
class Foo<br>
{<br>
    const VERSION = '1.0';<br>
    const DATE_APPROVED = '2012-06-01';<br>
}<br>

`?>`

### Function Name:
Function names MUST be declared in camelCase()  <br/>
#### Example: 
public function confirmOrder($peremeter)<br/>
    {<br/>
      //codes<br/>
    }<br/>
### Package and Module Names:
Package or module name should in lower case and short. For multiple word variable the should in “lower_case_with_underscores”.<br/>

### Namespace and Class Names:
Namespaces and classes MUST follow an "autoloading" PSR: [PSR-0, PSR-4]. This means each class is in a file by itself and is in a namespace of at least one level: a top-level vendor name. Class names MUST be declared in StudlyCaps. Code written for PHP 5.3 and after MUST use formal namespaces.<br/>
#### Example:(PHP 5.3 and later:)
`<?php`<br>

namespace Vendor\Model;<br>
class Foo<br>
{}<br>

`?>`
### Conditional Statements:
Conditional statement should be like shown in example.
#### Example:
@if (condition)<br>
         //statements<br>
 @endif<br>
### Commenting:
Inside blade templating commenting will be done like this {{-- comment--}}.
### Indentation:
Indentation should always reflect logical structure. Use real tabs and not spaces, as this allows the most flexibility across clients.
#### Example:
[tab]$foo   = 'somevalue';<br>
[tab]$foo2  = 'somevalue2';<br>
//For associative arrays, each item should start on a new line when the array contains more than one item:
$query = new WP_Query( array( 'ID' => 123 ) );<br>
