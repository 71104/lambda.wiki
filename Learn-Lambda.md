# Tutorial

Lambda is a simple, functional, statically typed programming language that transpiles to JavaScript.

You can use it to develop for both [Node](http://nodejs.org/) and the browser, or any other JavaScript environment.

## Introduction

Some previous JavaScript development experience is needed to read this tutorial, which is mainly intended for people coming from that language.

The name "Lambda" comes from the [lambda calculus](http://en.wikipedia.org/wiki/Lambda_calculus). Basically, Lambda is a polymorphic lambda calculus with a [Hindley-Milner type system](http://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system).

Advocates might object polymorphic lambda calculus is generally not Turing-complete (meaning its computational power is limited and not every program can be written in it). To solve this problem Lambda provides a `fix` keyword that evaluates to the [Z combinator](http://en.wikipedia.org/wiki/Fixed-point_combinator#Strict_fixed_point_combinator) and is arbitrarily typed to `(T => T) => T`.

## Set up

Prerequisites: [Node.js](http://nodejs.org/).

Use the following command to install and start Lambda:

```bash
$ sudo npm i -g lambda
```

You must not specify `sudo` if you are on Windows of course.

After a successful installation you can start the Lambda evaluator using the `lambda` command:

```bash
$ lambda
> 
```

Type a simple expression to test everything is working correctly:

```bash
> console.log 'hello, world!'
hello, world!
> 
```

## Data

The data types that can be handled by a Lambda program are very similar to JavaScript's ones, the reason being Lambda programs must be able to interact with JavaScript API provided by the environment (browser, [Node](http://nodejs.org/), etc.).

But there are some differences. First difference: **all the data in Lambda is immutable**. And believe me, if you are going to spend all your life reading and writing code you are going to thank me.

Here's the full table of data types you will be dealing with while developing in Lambda (_T_ indicates a generic type):

| Type                   | Name        | Description                                                    |
| ---------------------- | ----------- | -------------------------------------------------------------- |
| undefined              | `undefined` | The value `undefined`                                          |
| null                   | `null`      | The value `null`                                               |
| booleans               | `bool`      | `true` and `false`                                             |
| complex numbers        | `complex`   | [Complex numbers](http://en.wikipedia.org/wiki/Complex_number) |
| floating point numbers | `float`     | Floating point numbers                                         |
| Integers               | `int`       | Signed integer numbers                                         |
| Strings                | `string`    | Sequences of Unicode characters                                |
| Regular expressions    | `regex`     | [Regular expressions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) implemented by JavaScript |
| Objects                |             | Aggregates of other types                                      |
| Arrays                 | `T*`        | Sequences of many elements of the same type                    |
| Closures               | `T => T`    | Function references                                            |

Closures are function references. The reason they are listed as a data type is that Lambda, much like JavaScript, is a [functional language](http://en.wikipedia.org/wiki/Functional_programming) and as such it has first-class functions, which means you can pass functions as parameters to other functions or return one as a the result of another function.

This is what you do, for example, when you register an event handler in [jQuery](http://jquery.com/):

```javascript
$('button#my-button').on('click', function () {
	window.alert('Clicked!');
});
```

You are passing a function (reference) as the second argument to the `on` function of a jQuery object.

You would write that in Lambda in this way:

```lambda
($ 'button#my-button').on 'click' event ->
	window.alert 'Clicked!'
```

See the next section for more information about functions.

## Functions

This is how you write a simple function in Lambda:

```lambda
x -> x
```

That is the identity function, a function that receives one argument and returns it without doing anything. `x` is the argument, and what comes after the arrow symbol is the function body.

We could write that in JavaScript like this:

```javascript
function (x) {
	return x;
}
```

TBD

## Let and objects

The `let` statement allows you to assign values to variables before they are used.

Note: while this might seem an obvious requirement of any mainstream programming language, it is not so obvious in pure lambda calculus, where variables are only defined as function arguments and their value is therefore assigned later, when the function is invoked.

Here is an example `let` statement:

```lambda
let s = 'hello, world!' in console.log s
```

In JavaScript, this is equivalent to:

```javascript
var s = 'hello, world!';
console.log(s);
```

The basic syntax is `let <name> = <expression> in <rest-of-the-program>`.

You can also group definitions. For example, the following:

```lambda
let x = 3 in
let y = 5 in
console.log (+ x y) # prints 8
```

can be written as:

```lambda
let x = 3, y = 5 in
console.log (+ x y)
```

The `let` statement can also be used to define objects. If the name of the variable you declare happens to contain one or more dots (`.`), then you are defining one or more nested objects containing a field.

Example:

```lambda
let user.name.first = 'John',
	user.name.last = 'Doe',
	user.age = 35,
	user.sex = 'M' in
console.dir user
```

The above example will print something like `{ name: { first: 'John', last: 'Doe' }, age: 35, sex: 'M' }`, which is a JavaScript object containing some fields, including a nested object with other fields.

## Arrays and higher order functions

Similarly to JavaScript, array literals in Lambda are created using the square bracket syntax. Example:

```lambda
[1, 2, 3]
```

A major difference from JavaScript is that Lambda doesn't allow heterogeneous array. This expression will produce a type error:

```lambda
[false, 0, 'bogus', /regex/]
```

Lambda arrays have methods similar to the modern JavaScript [Array prototype](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/prototype): `forEach`, `filter`, `map`, `reduce`, `every`, and `some`.

TBD

## [To iterate is human, to recurse is divine](https://quotabl.es/quotes/50349)

If you look at [Functions](#functions) you will notice we only talked about anonymous functions. Lambda's syntax to define a function simply doesn't have a place to put the function's name.

We can use the `let` statement to assign the function to a variable so that we can later call it by name, like this:

```lambda
let sum = x, y -> + x y in
console.log (sum 13 45) # will print 58
```

That's great, but what if we need to implement a *recursive* function, that is a function that calls itself inside its body?

We need to use its name inside its body.

Let's try, for example, to implement a recursive version of the [factorial](http://en.wikipedia.org/wiki/Factorial) function. Let's try to compute and print the factorial of 5 (120). You might think of this:

```lambda
let factorial = n ->
	if < n 1
	then 1
	else * n (factorial (- n 1)) in
console.log (factorial 5)
```

But nope, it won't work; the `let` statement will definitely not allow you to use the defined name outside of the `in` part, so you can't use it in the initialization expression.

The predefined `fix` function solves the problem allowing one to build recursive functions. All we need to do is to define a function that receive its... "recursive version" as its first argument. `fix` will do the rest and pass the recursive function to our first argument.

Example:

```lambda
fix f, n ->
	if < n 1
	then 1
	else * n (f (- n 1))
```

Now we can write this:

```lambda
let factorial = fix f, n ->
	if < n 1
	then 1
	else * n (f (- n 1)) in
console.log (factorial 5)
```

which will definitely work.

`fix` is a so-called "fixed point combinator". If you are curious about how it works you can find more information [here](http://en.wikipedia.org/wiki/Y_combinator).

Wondering what that has to do with the [famous startup accelerator](http://www.ycombinator.com/) in Silicon Valley? Well, as far as I know [Paul Graham](http://www.paulgraham.com/), its founder, is very passionate about functional programming. :)

## Types

TBD