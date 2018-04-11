##
- overall implicitness of a project

## Implicit Conversion
- local vs non-local (from scala.* vs from other project dependencies)
  - overview
  - top N types
- implicit conversion that has take implicit parameters (how many)
  - overview
  - examples with the most parameters
- implicit conversion that has take type parameters (how many)
  - overview
  - examples with the most types
  - can we detect higher-kinder types?
- crazy implicit conversion:
  ```scala
  implicit def unapplyMMFA[TC[_[_]], M0[_[_], _], M1[_[_], _], F0[_], A0](implicit TC0: TC[M0[M1[F0,?], ?]]):
    Unapply[TC, M0[M1[F0,?], A0]] {
      type M[X] = M0[M1[F0,?], X]
      type A = A0
    } =
      new Unapply[TC, M0[M1[F0,?], A0]] {
        type M[X] = M0[M1[F0,?], X]
        type A = A0
        def TC = TC0
        def leibniz = Leibniz.refl
      }
  ```
- multiple implicit conversion hops
  ```scala
  import scala.language.implicitConversions
  class A
  class B
  class C
  class D

  implicit def a2b(implicit x: A): B = new B
  implicit def b2c(implicit x: B): C = new C
  implicit def c2d(implicit x: C): D = new D

  def x(implicit d: D) = 0

  implicit val a = new A

  x
  ```
- implicit conversion class vs def vs val/object of type A=>B
- implicit conversion as implicit def in apply in a companion object
- implicit conversion for type classes

## Type classes
- overview
- top N
- types of arguments
- how many are done using macros
- how many type parameters
- how many parameters
- local vs non-local
- type evidence
  - ClassTag, TypeTag, Manifest
  - A =:= B 	A must be equal to B
  - A <:< B 	A must be a subtype of B
  - A <%< B 	A must be viewable as B
  - A => B      A conversion from A to B

## Other type parameters that are not intended for type classes  