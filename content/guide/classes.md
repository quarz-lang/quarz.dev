+++
title = "Classes, data and enums"
description = "Classes with declared fields, immutable records, sum types, modules and extensions."
weight = 1
+++

In a Quarz program,
classes, fields and methods are declared once and fixed: there is no
reopening of classes, no `define_method`, no `method_missing` and no
`eval`, so every call is resolved when the program is compiled.

## Classes

Fields are declared with their types. A field is immutable unless it
says `var`; an immutable field is assigned only in `initialize`.

```quarz
class Account
  @id: Int                  # immutable field: assigned only in initialize
  var @balance: Int = 0     # mutable field
  attr_reader :id, :balance

  def initialize(@id: Int); end

  def deposit(amount: Int)
    raise ArgumentError, "amount must be positive" unless amount > 0
    @balance += amount
  end

  override def to_s -> String = "account #{id}: #{balance}"
end

acct = Account.new(1)
acct.deposit(50)
puts acct                   # => account 1: 50
```

A method that replaces one its class inherits says so with `override`
(here `Object#to_s`, which every object has). Leaving the word out
where a method replaces another with a body is an error, as is writing
it where the method replaces nothing: the word tells the reader, and
the compiler, that an override is meant.

Parameters and return types are written on methods; a method without
a return type, like `deposit`, is `-> Void`: it returns nil.
`def initialize(@id: Int)` assigns the field from the parameter, and a
one-line method is written with `=`. The example also uses
`attr_reader`, `raise ... unless`, `#{}` interpolation, and `puts`,
which calls `to_s`.

An `@` parameter of `initialize` also declares its field when nothing
else does: the class body, a superclass and an earlier parameter. So a
class whose `initialize` takes each field needs no declarations of its
own. `var @x: T` declares a mutable field. Where the field is declared,
the parameter may leave its type out, and takes the field's; a type it
writes must be one the field holds (`@x: Int | String` for an `Int`
field is an error).

```quarz
class Order
  attr_reader :id, :items

  def initialize(@id: Int, var @items: Array[String]); end   # declares both fields

  def add(item: String)
    @items = @items.push(item)
  end
end

class Point
  @x: Int
  @y: Int
  attr_reader :x, :y

  def initialize(@x, @y); end     # declared in the body: the parameters take their types
end

o = Order.new(7, ["tea"])
o.add("cake")
puts o.items.inspect            # => ["tea", "cake"]
puts Point.new(1, 2).y          # => 2
```

Declare a field in the body when it has an initializer, like `@balance`
above, or when the class has several `initialize`s: the fields are then
read in one place.

## Data

`data` declares an immutable record: fields, a constructor, readers,
`==`, `to_s` and `with` come for free.

```quarz
data Point = (x: Int, y: Int)

p1 = Point.new(1, 2)
p2 = p1.with(y: 10)         # a copy with one field changed
puts p2                     # => Point(x: 1, y: 10)
puts p1 == Point.new(1, 2)  # => true
```

A `data` type can have a body with methods, like a class:
`data Line(from: Point, to: Point) ... end`.

## Enums

An `enum` is a type with a fixed set of variants, each of which may carry
fields. `case`/`in` on it must cover every variant; a missing one is a
compile error.

```quarz
enum Shape
  variant Circle(radius: Float)
  variant Rect(width: Float, height: Float)

  def area -> Float
    case self                 # every variant must be covered
    in Circle(radius:) then Math::PI * radius ** 2
    in Rect(width:, height:) then width * height
    end
  end
end

shapes = [Shape::Circle.new(1.0), Shape::Rect.new(2.0, 3.0)]
puts shapes.map(&:area).sum   # => 9.141592653589793
```

In a pattern, `in Circle(radius:)` binds the field; there are array,
hash, pin and guard patterns too.

## Modules

Modules are namespaces and mixins. A module can declare
`abstract` methods, and a class that includes it must define them: the
compiler checks it, so a module is also an interface.

```quarz
data Version(major: Int, minor: Int)
  include Comparable[Version]
  def <=>(other: Version) -> Int
    [major, minor] <=> [other.major, other.minor]
  end
end

puts Version.new(1, 2) < Version.new(1, 10)   # => true
```

## Extensions

Since classes cannot be reopened, a method is added to an existing type
with an `extension` inside a module, and used where the module is
activated with `using`. The method is visible only in the file, class or
method that says `using`, so a library's extensions never leak into the
programs that use it.

```quarz
module Shout
  extension String
    def shout -> String = upcase + "!"
  end
end

using Shout
puts "hello".shout          # => HELLO!
```

## Further reading

The design document [Syntax](https://github.com/quarz-lang/quarz/blob/main/docs/01-syntax.md)
has the full rules and the reasons behind them.
