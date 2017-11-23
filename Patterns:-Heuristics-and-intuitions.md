Here are some of the heuristics and intuitions we can use in order to identify the patterns automatically. Each pattern has at least two parts (e.g. the Implicit Context pattern has at least the context definition, the consumer function definition, and the call site). In any given codebase, any subset of the parts for a pattern can be present (e.g. a library might have some parts of the Typeclass Pattern, whereas a consumer of the library might have different parts). For each pattern, there is a subtitle indicating ways to identify each part.

## Summary

Both Implicit Conversion and Implicit Class Extension are fairly distinct uses of implicits, perhaps because they are described in the official documentation and have language constructs specifically designed to support them (e.g. `implicit class`). Also, I am assuming that any synthetic wrapper function (described later) is either a class extension or an implicit conversion. After manual inspection, this assumption holds true in the project `scalacheck`. If it holds for every project, there is a fairly easy way to tell the difference between the two [shown here](https://github.com/PRL-PRG/scalafix-rule-workshop/blob/blorente/heuristics-tests/src/test/scala/heuristics/ClassificationTest.scala).

For Type Classes and Implicit Context are a bit harder to distinguish, because of some overlap in the implementation. Specifically, both patterns can use `implicit object`s to implement some functionality which will then be pasted into the call site, so it is not enough to determine the kind of the parameter being pass at call time to determine whether an implicit parameter is a Type Class instance or Context.

## [Implicit Conversion](https://github.com/PRL-PRG/scalafix-rule-workshop/wiki/Patterns:-Implicit-Conversions)
### Declaration
For this case, I think it is easier to try to identify the application first. From that, we can see what the target (T) and source (S) types are, and look for a val/var/def/object.apply definition that provides a signature similar to S => T. [By definition](https://docs.scala-lang.org/tour/implicit-conversions.html), that will be an implicit conversion.

One intuition I have from the projects reviewed is that the definition is **usually** an `implicit def`, and it **usually** has one parameter, **usually** with concrete types in both the parameter and the return value.

### Application
To identify an application, we have to look for a **synthetic** of the form `fqn.of.the.conversionFunction(*)` (note the star as the argument list). This indicates that the compiler has inserted a wrapper call around whatever value we need to implicitly convert. 

It may be the case that several `ResolvedName`s have positions that fall into the range of the synthetic's position. This may be the case if, for example, what we are converting is a variable instead of a literal ([example](https://github.com/PRL-PRG/scalafix-rule-workshop/blob/0eb18426a648f7646c027fa9b7f39a5435a62a50/src/test/scala/heuristics/ImplicitClassExtensionTest.scala#L68))

## [Implicit Class Extension](https://github.com/PRL-PRG/scalafix-rule-workshop/wiki/Patterns:-Implicit-Class-Extension)

### Declaration
A class extension declaration is easy to identify. [The official documentation states](https://docs.scala-lang.org/overviews/core/implicit-classes.html) that implicit classes were created for this purpose, and a class can only be extended via an `implicit class`. Therefore, if we find an implicit with the kind `implicit class` (or `implicit case class`), it is safe to assume that the intention is to use this pattern.

There are some cases that blur the line between implicit conversion and class extension, such as [this one](https://github.com/PRL-PRG/scalafix-rule-workshop/wiki/Patterns:-Implicit-Class-Extension#taken-from-scalascala)

### Application
Similar to the Implicit Conversion, the application of a class extension is represented as a function call with a star as the argument list. However, the key difference is that the call will be to the constructor of the extender class. This means that the return type name will coincide with that of the function name.

## [Type classes](https://github.com/PRL-PRG/scalafix-rule-workshop/wiki/Patterns:-Type-Classes)
### Interface declaration
The interface of a type class is usually a `trait` (could be an `abstract class`, but I have never seen it), with one or more type parameters. Not much more to it, no implicits anywhere.

### Default implementations
The default implementations are usually implemented as `implicit object`s inside a companion object for the trait. They usually have well-defined type parameters, and a `def` with a parameter of the type they define the class for.

   ```scala
   object Jsonable{
     implicit object StringJsonable extends Jsonable[String]{
       def serialize(t: String) = Json.Str(t)
     }
     //...
   }
   ```
To match this, we might need a number of data points:
  - The names usually follow a pattern (`StringJsonable`, `IntJsonable`... extend `Jsonable`).
  - The most likely scenario is that the implicit objects are 1 level deep in the inheritance tree. In other words, they inherit from a trait directly, and that trait does not explicitly inherit from anything.
  - The most likely scenario is that they pass one type parameter to the type of their parent.
  - Slightly less universal, but more often than not this parameter will be a primitive/Scala built-in.

Another way to define an implementor is to have an object with `implicit val/var`s that implement the correct type parameters, and define a `def` with generic type parameters that calls the appropriate `val/var`.

 ```scala
  // From: https://blog.scalac.io/2017/04/19/typeclasses-in-scala.html
  object Show {
    def show[A](a: A)(implicit sh: Show[A]) = sh.show(a)
    implicit val intCanShow: Show[Int] =
      new Show[Int] {
        def show(int: Int): String = s"int $int"
      }
    }
 ```

### User defined implementations
The beauty of type classes is that users can define their own implementations without modifying the current ones. Therefore, it is possible that we might find such `implicit object`s in user code with no context. If we find one that fits the pattern (it has a type parameter but refines it to a concrete type), we can assume it's part of a type class.

### Consumer function declaration

To identify functions that consume type classes, we need to either:
  - Find the construct `implicitly[traitSignature].function` in the function body. I haven't looked yet, but I'm sure semanticdb has some construct for this.
  - Check that the function has a type parameter and it takes an implicit parameter that also has a that type parameter. For this we need superficial type information, or to manually parse the types of what we already have.
   ```def convertToJson[T](x: T)(implicit converter: Jsonable[T]): Json = converter.serialize(x)```

### Call site

I haven't looked at an example's semanticdb yet, so I can't say for sure what the compiler inserts.

## [Implicit Context](https://github.com/PRL-PRG/scalafix-rule-workshop/wiki/Patterns:-Implicit-Context)
### Implicit Declaration
This one is tricky, because in isolation almost any `implicit` `val`, `var`, `def` or `object` can potentially be a parameter. Outside of having a list of the most used parameter names or introspection on the defined object, it's hard to decide.

### Consumer Definition
Usually, a consumer for the context takes one or more implicit parameters, and the context normally is of a concrete type (no type parameters). This should be easy to check without much more work, with very basic type information.

### Call Site
This is even more general, as virtually any function call that is passed an implicit parameter (represented in semanticdb as a synthetic with a position equal to that of the end of a function).

However, we can get the name and kind of the parameter from here, which can give us a clue about how much functionality there is in the parameter.

