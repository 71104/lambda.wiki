# Tutorial

Lambda is a simple, functional, statically typed programming language that compiles to JavaScript.

You can use it to develop for both [Node](http://nodejs.org/) and the browser, or any other JavaScript environment.

## Contents

- [Introduction](#introduction)
- [Set up](#set-up)
- [Comments](#comments)
- [Data](#data)
- [Operators](#operators)
- [Choices](#choices)
- [Functions](#functions)
- [Let and objects](#let-and-objects)
- [Arrays and higher order functions](#arrays-and-higher-order-functions)
- [To iterate is human, to recurse is divine](#to-iterate-is-human-to-recurse-is-divine)
- [Types](#types)
  - [`unknown`](#unknown)

## Introduction

Some previous JavaScript development experience is needed to read this tutorial, which is mainly intended for people coming from that language.

The name "Lambda" comes from the [lambda calculus](http://en.wikipedia.org/wiki/Lambda_calculus), which Lambda is derived from.

## Set up

Prerequisites: [Node.js](http://nodejs.org/).

Use the following command to install Lambda:

```bash
$ sudo npm i -g lambda
```

Of course you must not specify `sudo` if you are on a Windows command prompt.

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

To _compile_ a Lambda file into JavaScript, instead, launch the lambda command followed by a file path, e.g.:

```bash
$ lambda foo.lambda
```

The above will produce a `foo.js` file.

If you use [Grunt](http://gruntjs.com/) or [Gulp](http://gulpjs.com/) you might want to have a look at their respective [plugins](TBD).

## Comments

We will be sometimes using comments in the code snippets of this tutorial.

Lambda doesn't have multi-line comments, only single-line comments and they are started by the hash symbol (`#`), much like in [Python](https://www.python.org/).

This is a commented hello-world program:

```lambda
# this is a comment
console.log 'hello, world!'
# this is another one
```

## Data

The data types that can be handled by a Lambda program are very similar to JavaScript's ones, the reason being Lambda programs must be able to interact with JavaScript APIs provided by the environment (browser, [Node](http://nodejs.org/), etc.).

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
| Arrays                 | `T*`        | Sequences of many elements of the s