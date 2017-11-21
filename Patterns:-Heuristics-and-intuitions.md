Here are some of the heuristics and intuitions we can use in order to identify the patterns automatically. Each pattern has at least two parts (e.g. the Implicit Context pattern has at least the context definition, the consumer function definition, and the call site). For each pattern, there is a subtitle indicating ways to identify each part.

## [Implicit Conversion](https://github.com/PRL-PRG/scalafix-rule-workshop/wiki/Patterns:-Implicit-Conversions)
### Declaration
For this case, I think it is easier to try to identify the application first. From that, we can see what the target (T) and source (S) types are, and look for a val/var/def/object.apply definition that provides a signature similar to S => T. [By definition](https://docs.scala-lang.org/tour/implicit-conversions.html), that will be an implicit conversion.

### Application
To identify an application, we have to look for a **synthetic** of the form `fqn.of.the.conversionFunction(*)` (note the star as the argument list). This indicates that the compiler has inserted a wrapper call around whatever value we need to implicitly convert. 

The position in source of this call will coincide exactly with that of the `ResolvedName` (from `ctx.names`) that needs to be converted.

## [Implicit Class Extension](https://github.com/PRL-PRG/scalafix-rule-workshop/wiki/Patterns:-Implicit-Class-Extension)

### Declaration
A class extension declaration is easy to identify. [The official documentation states](https://docs.scala-lang.org/overviews/core/implicit-classes.html) that implicit classes were created for this purpose, and a class can only be extended via an `implicit class`. Therefore, if we find an implicit with the kind `implicit class` (or `implicit case class`), it is safe to assume that the intention is to use this pattern.

### Application
Similar to the Implicit Conversion, the application of a class extension is represented as a function call with a star as the argument list. However, there are key differences:

  - The call will be to the constructor of the extender class. This means that the return type name will coincide with that of the function name.
  - The original value is _not present_ in the `ResolvedNames`, and is instead passed as a parameter to the function call. This means that we can no longer match by exact position. Instead, we will need to find two `ResolvedName`s `i, j` such that, for synthetic call `c`, `(i.pos.end+1 == c.pos.start)` and `(j.pos.start - 1 == c.pos.end)`, **without whitespace**.


