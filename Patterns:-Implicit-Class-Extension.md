
## Implicit classes to extend functionality

The simplest use of implicit classes, to extend the functionality of an existing class without modifying it:

```scala
object ImplicitClasses {
    // Here, "Hello" extends String to add an extra function named "hello"
    implicit class Hello(s: String) { def hello = s"Hello, $s" }
    def test = {
    	// Here, it assumes that "World" is of class Hello.
    	println( "World".hello )
    }
}

scala> ImplicitClasses.test
Hello, World
```

### Examples

#### Taken from `airbnb/aerosolve`**

In file `com/airbnb/aerosolve/training/pipeline/PipelineTestingUtil.scala`

Rather unexciting use of implicit classes to extend the functionality of the tuples.

```scala
  implicit class Tupple4Add(t: (Long, Long, Long, Long)) {
    def +(p: (Long, Long, Long, Long)) = (p._1 + t._1, p._2 + t._2, p._3 + t._3, p._4 + t._4)
  }

  implicit class Tupple2Add(t: (Long, Long)) {
    def +(p: (Long, Long)) = (p._1 + t._1, p._2 + t._2)
  }
```

#### Taken from `scala/scala`**
In file [`src/library/scala/collection/immutable/Stream.scala`](https://github.com/scala/scala/blob/29f3eace1e1ed388ae6553c6b7aceb279e585848/src/library/scala/collection/immutable/Stream.scala#L585)

I'm somewhat confused about this one. On the one hand, the purpose is clearly to extend the functionality of the class with another class, which would fall under this pattern. On the other hand, it is implemented with an implicit conversion, not an implicit class:

```scala
  /** A wrapper class that adds `#::` for cons and `#:::` for concat as operations
   *  to streams.
   */
  class ConsWrapper[A](tl: => Stream[A]) {
    def #::(hd: A): Stream[A] = cons(hd, tl)
    def #:::(prefix: Stream[A]): Stream[A] = prefix append tl
  }

  /** A wrapper method that adds `#::` for cons and `#::: for concat as operations
   *  to streams.
   */
  implicit def consWrapper[A](stream: => Stream[A]): ConsWrapper[A] = new ConsWrapper[A](stream)
```