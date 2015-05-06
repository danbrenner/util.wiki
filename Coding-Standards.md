This is an overview of the coding standards we use for all code here at Talent Inc. All new code added to the system should adhere to these standards, unless there is a compelling reason not to do so.
Unsurprisingly, the level of conformance of existing code in the system varies. When making changes to existing code, please ensure that any code added conforms to these standards, but avoid reformatting existing code unless required as part of the update.

Code in external libraries should not be modified unless absolutely necessary.

## Editor Settings
### Tabs vs Spaces
In order to make this as simple as possible, we will be using tabs, not spaces. Feel free to set how many spaces your editor uses when it displays tabs, but make sure that when you save the file, it's saving tabs and not spaces. This way, we can each have the code be displayed the way we like it, without breaking the layout of the actual files.

### Linefeeds
Ensure that your editor is saving files in the UNIX format. This means lines are terminated with a linefeed/newline (**LF**), not with a CR/LF combo as they are on Windows, or CR as on old-school Macs. Any decent editor should be able to do this, but it might not always be the default. Know your editor.

## Naming Conventions
### Variable Names
Variable names should be in all lowercase, with words separated by an underscore.

Example:

    /* wrong */
    $currentuser
    $currentUser

    /* right */
    $current_user

Names should be descriptive, but concise. We don't want huge sentences as our variable names, but typing an extra couple of characters is always better than wondering what exactly a certain variable is for.

### Loop Indices
The only situation where a one-character variable name is allowed is when it's the index for some looping construct. Feel free to use a better name, like **$counter,** but if you do use a single character variable, the index of the outer loop should always be **$i**. If there's a loop inside that loop, its index should be **$j**, followed by **$k**, and so on. If the loop is being indexed by some variable with a meaningful name, this guideline does not apply.

Example:

    for ($i = 0; $i < $outer_size; $i++) {
    	for ($j = 0; $j < $inner_size; $j++) {
    		foo($i,$j);
    	}
    }

### Function Names
Functions should also be named descriptively. We're not programming in C; we don't want to write functions called things like **stristr()**. Again, all lower-case names with words separated by a single underscore character. Function names should preferably have a verb in them somewhere. Good function names are **print_login_status()**, **get_user_data()**, etc.

### Function Arguments
Arguments are subject to the same guidelines as variable names. We don't want a bunch of functions like: **do_stuff($a,$b,$c)**. In most cases, we'd like to be able to tell how to use a function by just looking at its declaration. It's great if parameters are documented, but the purpose of the function should be relatively clear even without documentation.

### Summary
The basic philosophy here is to not hurt code clarity for the sake of laziness. This has to be balanced by a little bit of common sense, though; **print_login_status_for_a_given_user()** goes too far, for example; that function would be better named **print_user_login_status()**, or just **print_login_status()**.

### Include Files
Include files should generally be named like **somename.inc.php**. The exception to this rule is that classes should be defined within their own file, which should be named **class.classname.php**.

## Code Layout
### Always include the braces
This is another case of being too lazy to type 2 extra characters causing problems with code clarity. Even if the body of some construct is only one line long, do not drop the braces.

Examples:

    /* These are all wrong. */
    if ($condition)  do_stuff();
    if ($condition)
        do_stuff();
    while ($condition)
        do_stuff();
    for ($i = 0; $i < size; $i++)
        do_stuff($i);

    /* These are right. */
    if ($condition) {
        do_stuff ();
    }
    while ($condition) {
        do_stuff ();
    }
    for ($i = 0;$i < size;$i++) {
        do_stuff ();
    }

### Where to put the braces
This one is a bit of a holy war, but we're going to use two styles which maximize readability without taking up too much space.

For language constructs (**if,else,while,switch,for,foreach**), the opening brace either follows the statement or is on the next line indented to the same level as the statement.

For classes, functions and methods, the opening brace is always on its own line, again indented to the same level as the statement.

The closing brace is on its own line indented to the same level as the statement.

Either is acceptable. Do not change existing code from one acceptable format to the other, it just causes noise when trying to find real modifications in the changelog.

Examples:

    if ($condition) {
        while ($condition2) {
            ...
        }
    } else {
        ...
    }
    
    if ($condition)
    {
        while ($condition2)
        {
            ...
        }
    }
    else
    {
        ...
    }
    
    for ($i = 0;$i < $size;$i++) {
        ...
    }
    
    for ($i = 0;$i < $size;$i++)
    {
        ...
    }
    
    while ($condition) {
        ...
    }
    
    while ($condition)
    {
        ...
    }
    
    switch ($condition) {
        case: 1
            ...
        default:
            ...
    }
    
    switch ($condition)
    {
        case: 1
            ...
        default:
            ...
    }
    
    // Note that this is the only correct way to format braces for functions
    function do_stuff()
    {
        ...
    }
    
    // Note that this is the only correct way to format braces for classes
    class some_class
    {
        function some_method()
        {
            ...
        }
    }

### Where to put PHP tags
Don't indent PHP opening and closing tags, and leave them on their own line, unless it's part of HTML that should span one line:

    <?php
        // This is fine
        $blah = 6;
        $result = do_something();
    ?>

    <?php
    // This is also fine (you don't have to indent code within PHP tags)
    $blah = 6;
    $result = do_something();
    ?>

It's acceptable to do this in a block of HTML, for example:

    <div id="<?php print($id);?>"></div>

When mixing **JavaScript** and **PHP**, please make sure the tags are on their own line (unless they're part of a one-line statement), and follow their own indentations, independent of the JS indentation:

    function do_a_js_thing()
    {
        var blah = 0;
    <?php
        if (!empty($value)) {
    ?>
        blah = <?php pj($value);?>;
    <?php
        }
    ?>
    }

PHP files should not have a **?>** closing tag at the end of the file; this leads to any trailing whitespace being sent to the browser and causes havoc for any scripts attempting to set cookies or send http headers (leading to the infamous "Headers already sent" error). Instead, place the following comment at the end of the file, followed by a single newline:

    <?php
    $result = some_function($arg);
    echo $result;
    
    // end of script

### Array Formatting

Arrays should be presented with a single tab indenting each **index => value**, row, and spaces separating the value from the index. You may use multiple spaces after the index to allow the values to align in a column for enhanced readability, DO NOT use tabs between the index and value. Feel free to use trailing commas when writing PHP code; just be aware that this can cause problems in JavaScript under IE.

Examples:

    array(
        'key1'   => 'value1',
        'index1' => 'value2',
    );
    array(
        'key1'   => 'value1',
        'index1' => array(
            'subkey1' => 'value2',
        ),
    );

### Use spaces between tokens

This is another simple, easy step that helps keep code readable without much effort. Whenever you write an assignment, expression, etc.. always leave one space between the tokens. Basically, write code as if it were English. Put spaces between variable names and operators. Don't put spaces just after an opening bracket or before a closing bracket. Don't put spaces just before a comma or a semicolon.

For any conditional/loop structures, place a space before the opening bracket, and after the closing bracket.

In function definitions and calls, do not put a space after each comma.

When concatenating strings and variables, there should be no space between a quoted string and the concatenation dot **(.)**, and a single space between a variable / function call / constant and the dot.
This is best shown with a few examples.

Examples:

    /* Each pair shows the wrong way followed by the right way. */

    $i=0;
    $i = 0;

    if($i<7) ...
    if ($i < 7) ...

    if ( ($i < 7)&&($j > 8) ) ...
    if (($i < 7) && ($j > 8)) ...

    do_stuff( $i, "foo", $b );
    do_stuff($i,"foo",$b);

    for($i=0; $i<$size; $i++) ...
    for ($i = 0;$i < $size;$i++) ...

    $i=($j < $size)?0:1;
    $i = ($j < $size) ? 0 : 1;

    $str = 'Some ' . $variables . ' concatenated '.$together.' with a newline.'.PHP_EOL;
    $str = 'Some '. $variables .' concatenated '. $together .' with a newline.'. PHP_EOL;

### Operator Precedence

Do you memorize exact precedence of all the operators in PHP? Neither do I. Don't guess. Always make it obvious by using brackets to force the precedence of an equation so you know what it does. Here's a very simple example:

    /* What's the result? It's a bit unclear. */
    $bool = $i < 7 && $j > 8 || $k == 4;

    /* Now you can be certain what I'm doing here. */
    $bool = ($i < 7 && $j < 8 ) || $k == 4;

When writing more complex expressions, this becomes crucial.

## SQL Statements
### SQL code layout

Break statement sections onto their own lines. Feel free to indent everything but the first line to indicate that everything that follows is an extension of the initial line. Here's a sample of how SQL code should look. Note where the lines break, the capitalization, and the use of brackets.

    SELECT a.field1 AS something,a.field2,b.field3
    	FROM table1 AS a
    	JOIN table2 AS b ON b.this=a.this
    	WHERE a.this='that' AND a.this2='that2'

## General Guidelines
### Code Comments

You're likely familiar with the usual inline comments which describe what the program is doing, and make life easier for any poor soul who might be tasked with maintaining the code in the future.

In addition, commenting any tricky, obscure, or otherwise not-immediately-obvious code is clearly something we should be doing. Especially important to document are any assumptions your code makes, or preconditions for its proper operation. Any one of the developers should be able to look at any part of the application and figure out what's going on in a reasonable amount of time.

### Quoting strings

There are two different ways to quote strings in PHP - either with single quotes or with double quotes. The main difference is that the parser does variable interpolation in double-quoted strings, but not in single quoted strings. Because of this, you should always use single quotes unless you specifically need variable interpolation to be done on that string. This way, we can save the parser the trouble of parsing a bunch of strings where no interpolation needs to be done.

Unless there is a specific reason to embed a variable directly in a string we prefer to use single quotes and concatenation. This makes it much easier to spot the use of variables, and decreases the chances of incorrectly escaping user data. It's also much easier to parse by most editors for keyword highlighting.

Note that nearly all of the escape sequences that exist for double-quoted strings will not work with single-quoted strings, so if you need an embedded newline or tab, you should use a double-quoted string.

Examples:

    /* wrong */
    $str = "This is a really long string with no variables for the parser to find."
    $str = "This is a string with $embedded $variables.";

    /* right */
    $str = 'This is a really long string with no variables for the parser to find.'
    $str = 'This is a string with '. $embedded .' '. $variables .'.';

### Long strings

If you need to define a long string, like a portion of HTML, use the heredoc syntax. This will be a lot easier than worrying about quotes.

Example:

    $html = <<<EOT
    <a href="http://www.google.com/">
    	<img src="image.jpg" alt="Cat doing something hilarious" title="Cat doing something hilarious" />
    </a>
    EOT;

### Associative Array Keys

In PHP, it's possible to use a literal string as a key to an associative array without quoting that string. We don't want to do this; the string should always be quoted to avoid confusion and it will generate a PHP notice for an uninitialized constant. Note that this is only when we're using a literal, not when we're using a variable.

Examples:

    /* wrong */
    $str = "This is a really long string with no variables for the parser to find."
    $str = "This is a string with $embedded $variables.";

    /* right */
    $str = 'This is a really long string with no variables for the parser to find.'
    $str = 'This is a string with '. $embedded .' '. $variables .'.';

### Magic Numbers

Don't use them. Use named constants for any literal value other than obvious special cases. Basically, it's OK to check if an array has 0 elements by using the literal **0**. It's not OK to assign some special meaning to a number and then use it everywhere as a literal. This hurts readability and maintainability. Included in this guideline is that we should be using the constants **TRUE** and **FALSE** in place of the literals **1** and **0**; even though they have the same values, it's more obvious what the actual logic is when you use the named constants.

### Shortcut Operators

The only shortcut operators that cause readability problems are the shortcut increment (**$i++**,**++$i**) and decrement (**$j--**,**--$j**) operators. These operators should not be used as part of an expression. They can, however, be used on their own line. Using them in expressions is just not worth the headaches when debugging.

Examples:

    /* wrong */
    $array[++$i] = $j;
    
    $array[$i++] = $k;
    
    /* right */
    $i++;
    $array[$i] = $j;
    
    $array[$i] = $k;
    $i++;

### Inline Conditionals / Ternary Operators

Inline conditionals should only be used to do very simple things. Preferably, they will only be used to do assignments, and not for function calls or anything complex at all. They can be harmful to readability if used incorrectly, so don't fall in love with saving typing by using them. Essentially, if you think you're being clever by using less characters, think twice; you're probably obfuscating the meaning of your code for the next person who has to read it.

    /* Bad place to use them */
    ($i < $size) && ($j > $size) ? do_stuff($foo) : do_stuff($bar);
    
    /* Decent place to use them */
    $min = ($i < $j) ? $i : $j;

### Uninitialized Variables

Don't use uninitialized variables. This will come up when checking which HTML form variables were passed, for example. Triggering notices can be avoided by using the built-in **isset()** function to check whether a variable has been set.

    /* Bad */
    if ($value) {
        ...
    }

    /* Good */
    if (isset($value)) {
        ...
    }

### Use **preg**, not **ereg**

PHP supports two regular expression libraries Perl-Compatible (**preg**) and POSIX Extended (**ereg**). The preg library is binary safe and much faster than ereg.

**Do not use** ereg functions.

When using regular expressions, the preferred pattern delimiter is the forward slash / as shown below. If your pattern contains a lot of literal forward slashes, use the exclamation mark ! as a delimiter instead.

Examples:

    /* Bad */
    if (ereg('something',$some_string)) {
        ...
    }

    /* Good */
    if (preg_match('/something/',$some_string)) {
        ...
    }

    /* Alternative, still good */
    if (preg_match('!something!',$some_string)) {
        ...
    }

### Global / $_REQUEST / $_SESSION variables

When dealing with variables of global scope, do not use the global **$variable** to allow access. Instead, use the **$GLOBALS** array **$GLOBALS['variable']**. Similarly, session variables should be referenced using the **$_SESSION** array.

When dealing with form input, any data must be accessed through the **$_REQUEST**, **$_POST** and **$_GET** autoglobal arrays. This makes it very easy to see which variables come from outside sources, which should be treated with the utmost care in regards to sanitization and validation.

Also, unless the variables **must** come from a post request, use the **$_REQUEST** array for input which may be in the query string.

Example:

    /* Bad */
    global ($variable);
    $variable = 'hello';

    /* Good */
    $GLOBALS['variable'] = 'hello';
