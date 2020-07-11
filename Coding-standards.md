In WordPress plugin development we basically follow [WordPress Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/), but for some parts we have our own coding standards and styles. 

## Add action/filter just before the function definition

Call `add_action()` or `add_filter()` first, then define the callback function.

```
add_action( 'init', 'flamingo_do_something', 10, 0 );

function flamingo_do_something() {
  ...
}
```

By doing it in this order, you can easily get a grasp of the correspondence between the hook and callback. This is useful especially when the function definition takes hundreds of lines.

At the time `add_action()` or `add_filter()` is called, it doesn't check if the callback function passed as the second parameter really exists, it only needs to know the name of the function.

When you register a single function to multiple hooks and feel this coding standard isn't applicable, you can simply ignore it.


## Always pass 4 parameters to add_action() and add_filter()

Pass up to the fourth parameter and explicitly set [`$accepted_args`](https://developer.wordpress.org/reference/functions/add_action/).

```
add_action( 'init', 'flamingo_do_something', 10, 0 );
// the fourth param $accepted_args is zero
```

The default value of `$accepted_args` is 1, and you need to increase the value when the callback function takes two parameters or more, but you may often forget to do so.

Another reason to do this is that, when the function is used not only for an action/filter callback, but also used as an independent function, and the function has default arguments, it may causes severe confusion.

```
add_action( 'init', 'flamingo_do_something' );

function flamingo_do_something( $arg1 = 'some value' ) {
}
```

In this example case, you will be unsure what will be in the `$arg1` because the _init_ action can pass a param of null value.

## Use `and` and `or` instead of `&&` and `||`

This is a relatively new rule I'm experimenting on the Contact Form 7 development. Use [`and` and `or` operators](https://www.php.net/manual/en/language.operators.logical.php), instead of `&&` and `||`, in a conditional expression, like this:

```
if ( $a < 1 and 2 < $b or $c < 3 and 4 < $d ) {
  ...
}
```

The conditional expression will become clearer and less confusing if you use `and` and `or`.

`and` and `or` work identically as `&&` and `||`, however, they have lower [precedence](https://www.php.net/manual/en/language.operators.precedence.php).

## Blank line usage

For readability, always insert a blank line before and after a control structure (if, while, foreach, etc.).

```
do_something();

if ( cond ) {
  do_another_thing();
}

$var = "value";
```

When you add a comment line before lines the comment explains, insert a blank line before the comment line.

```
do_something();

// this comment line explains following lines
$var = "value";
```

Exceptional cases are the first and last line in a function definition. You don't need blank lines there.

```
function flamingo_do_something() {
  // this comment line explains following lines
  $var = "value";

  if ( cond ) {
    do_another_thing();
  }
}
```

The golden rule is this - use blank lines aggressively when it makes the code more readable.

## No indent in the middle of a line

We use indentation only at the beginning of a line. Using indentation in the middle of a line doesn't improve readability much and only becomes troublesome when you add a line next to it.

```
// don't code like this!
array(
  'bla'             => "Bla",
  'bla_bla'         => "Bla bla",
  'bla_bla_bla'     => "Bla bla bla",
  'bla_bla_bla_bla' => "Bla bla bla bla",
);
```