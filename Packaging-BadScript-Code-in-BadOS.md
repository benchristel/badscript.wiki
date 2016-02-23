BadScript programs are grouped together into _packages_. If individual programs are the atoms of BadScript code, packages are like molecules: groups of programs that operate together in some useful way. Typically, a package is the smallest unit of code that you'd want to distribute to someone else, either as an application or as a library.

Each program in BadScript must specify which package it belongs to. This is done with the `this is` declaration at the top of the source file. 

```
this is greeting from badscript.demos

{ (name) "Hello, \(name)!" }
```

The pattern used above is `this is {program name} from {package name}`. This makes the `greeting` program importable only by other programs in the package `badscript.demos`.

Programs outside the `badscript.demos` package can't directly import individual programs from the `badscript.demos` package. Instead, they must import the _package root_ program, which has a slightly different package declaration syntax:

```
this is badscript.demos

greeting: import('greeting')
```

If I then wanted to use `badscript.demos` in one of my own programs, I could import it like this:

```
this is benchristel.greetingTest

{ (name) 
  "\(greeting(name)) We're using code from badscript.demos!"
}

greeting: import('badscript.demos').greeting
```

## Naming packages

A package name consists of two identifiers joined by a period. The first part of the package name identifies the creator of the package; the second part is the name of the project. This two-level identifier is used to prevent name conflicts between similar packages by different creators. For instance, I could create a JSON library called `benchristel.json`, while someone else could create `sambean.json`. Someone could then install both of these JSON libraries on their BadOS system, which would be useful if some applications used Sam's library and some used mine.

## Importing packages

Packages are imported with the `import` function, which takes a string and returns whatever.
