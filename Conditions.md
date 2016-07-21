### List of conditions

* [assert](#assert)
* [eq](#eq)
* [greater_than](#greater_than)
* [greater_than_or_equal](#greater_than_or_equal)
* [less_than](#less_than)
* [less_than_or_equal](#less_than_or_equal)
* [between](#between)
* [in_cyclic_order](#in_cyclic_order)
* [belong](#belong)
* [include](#include)
* [all](#all)
* [any](#any)
* [except](#except)
* [cond](#cond)
* [every](#every)
* [some](#some)
* [dig](#dig)

### assert

Evaluates that the value of a context's key is truthy.

Form: `assert <key>`

Example:
```ruby
  assert :idle
```

When `context = { idle: true }` => `true`

When `context = { idle: 'yes' }` => `true`

When `context = { idle: false }` => `false`

`key` is optional. If absent, the condition will be evaluated against the context itself.

### eq

Evaluates that the value of a context's key is equal (`#==`) to a given value.

Form: `eq <expected>, <key>`

Example:
```ruby
  eq 'Friday', :day_of_week
```

When `context = { day_of_week: 'Friday' }` => `true`

When `context = { day_of_week: 'Monday' }` => `false`

`key` is optional. If absent, the condition will be evaluated against the context itself.

### greater_than

Evaluates that the value of a context's key is greater than (`>`) a given value.

Form: `greater_than <expected>, <key>`

Example:
```ruby
  greater_than 21, :age
```

When `context = { age: 42 }` => `true`

When `context = { age: 21 }` => `false`

`key` is optional. If absent, the condition will be evaluated against the context itself.

### greater_than_or_equal

Evaluates that the value of a context's key is greater than or equal (`>=`) to a given value.

Form: `greater_than_or_equal <expected>, <key>`

Example:
```ruby
  greater_than_or_equal 21, :age
```

When `context = { age: 42 }` => `true`

When `context = { age: 21 }` => `true`

When `context = { age: 20 }` => `false`

`key` is optional. If absent, the condition will be evaluated against the context itself.

### less_than

Evaluates that the value of a context's key is less than (`<`) a given value.

Form: `less_than <expected>, <key>`

Example:
```ruby
  less_than 2_001, :year
```

When `context = { year: 1_984 }` => `true`

When `context = { year: 2_001 }` => `false`

`key` is optional. If absent, the condition will be evaluated against the context itself.

### less_than_or_equal

Evaluates that the value of a context's key is less than or equal (`<=`) to a given value.

Form: `less_than_or_equal <expected>, <key>`

Example:
```ruby
  less_than_or_equal 2_001, :year
```

When `context = { year: 2_001 }` => `true`

When `context = { year: 1_984 }` => `true`

When `context = { year: 2_016 }` => `false`

`key` is optional. If absent, the condition will be evaluated against the context itself.

### between

Evaluates that the value of a context's key is between (`from <= ? <= to`) two values.

Forms: 
  * `between <from>, <to>,  <key>`
  * `between from..to, key`

Example:
```ruby
  between 'B', 'D', :grade
```

When `context = { grade: 'C' }` => `true`

When `context = { grade: 'D' }` => `true`

When `context = { grade: 'E' }` => `false`

Example with Range:
``` ruby
  between 'B'..'D', :grade
```
`key` is optional. If absent, the condition will be evaluated against the context itself.

### in_cyclic_order

Behaves as `between` when `from` boundary is greater than or equal to `to` boundary.
When `from` is lesser than `to` evalutes that the value of a context's key satisfies `from >= ? && ? <= to`

Form: `in_cyclic_order <from>, <to>, <key>`

Between-like example:
```ruby
  in_cyclic_order 10, 18, :hour
```

When `context = { hour: 10 }` => `true`
When `context = { hour: 18 }` => `true`
When `context = { hour: 15 }` => `true`

When `context = { hour: 9 }` => `false`

Outside boundaries example:
```ruby
  in_cyclic_order 18, 10, :hour
```

When `context = { hour: 9 }` => `true`
When `context = { hour: 10 }` => `true`
When `context = { hour: 18 }` => `true`

When `context = { hour: 15 }` => `false`


`key` is optional. If absent, the condition will be evaluated against the context itself.

### belong

Evaluates that the value of a context's key belongs to (`#include?`) a given array/range.

Forms:
 - `belong <ary>, <key>`
 - `belong <rng>, <key>`

Example:
```ruby
  belong ['Saturday', 'Sunday'], :day_of_week
```

When `context = { day_of_week: 'Sunday' }` => `true`

When `context = { day_of_week: 'Monday' }` => `false`

`key` is optional. If absent, the condition will be evaluated against the context itself.

Example with range:

```ruby
  belong 'a'..'z', :char
```

### include

Evaluates that the value of a context's key includes (`#include?`) a given value.

Form: `include <member>, <key>`

Example:
```ruby
  include 'blue', :colors
```

When `context = { color: %w(blue red yellow) }` => `true`

When `context = { color: %w(black white) }` => `false`

`key` is optional. If absent, the condition will be evaluated against the context itself.

### all

Evaluates that all of the nested conditions are `true`.

Form: `all { sub-condition, ... }`

Example:
```ruby
  all do
    eq 'Friday', :day_of_week
    assert :idle
  end
```
When `context = { day_of_week: 'Friday', idle: true }` => `true`

When `context = { day_of_week: 'Monday', idle: true }` => `false`

### any

Evaluates that any of the nested conditions are `true`.

Form: `any { sub-condition, ... }`

Example:
```ruby
  any do
    eq 'Friday', :day_of_week
    assert :idle
  end
```
When `context = { day_of_week: 'Friday', idle: false }` => `true`

When `context = { day_of_week: 'Monday', idle: false }` => `false`

### except

Evaluates that any of the nested conditions are `false`.

Form: `except { sub-condition, ... }`

Example:
```ruby
  except do
    eq 'Friday', :day_of_week
    assert :idle
  end
```
When `context = { day_of_week: 'Friday', idle: true }` => `false`

When `context = { day_of_week: 'Friday', idle: false }` => `true`

When `context = { day_of_week: 'Monday', idle: true }` => `true`

When `context = { day_of_week: 'Monday', idle: false }` => `true`

### cond

Evaluates sub-pairs of conditions until one of such pairs evaluates to `true`.

Form: `cond { sub-condition, ... }`

Example:
```ruby
  cond do
    eq 'Saturday', :day_of_week
    eq 20, :hour

    eq 'Sunday', :day_of_week
    eq 18, :hour

    eq 16, :hour
  end
```
When `context = { day_of_week: 'Saturday', hour: 20 }` => `true`

When `context = { day_of_week: 'Saturday', hour: 21 }` => `false`

When `context = { day_of_week: 'Sunday', hour: 18 }` => `true`

When `context = { day_of_week: 'Sunday', hour: 19 }` => `false`

When `context = { day_of_week: 'Monday', hour: 16 }` => `true`

When `context = { day_of_week: 'Monday', hour: 17 }` => `false`

### every

Evaluates that all elements of a enumerable of a context's key satisfies a set of nested
conditions.

Form: `every { sub-condition, ... }`

Example:
```ruby
  every :people do
    greater_than_or_equal 21, :age
  end
```

When `context = { people: [{ name: 'Alice', age: 21 }, { name: 'Bob', age: 23 }] }` => `true`

When `context = { people: [{ name: 'Alice', age: 19 }, { name: 'Bob', age: 23 }] }` => `false`

As `key` argument is optional for simple conditions, an `every` condition could be specified as:

```ruby
  every :ages do
    greater_than_or_equal 21
  end
```

When `context = { ages: [21, 23] }` => `true`

When `context = { ages: [19, 23] }` => `false`

### some

Evaluates that some elements of a enumerable of a context's key satisfies a set of nested
conditions.

Form: `some { sub-condition, ... }`

Example:
```ruby
  some :people do
    greater_than_or_equal 21, :age
  end
```

When `context = { people: [{ name: 'Alice', age: 19 }, { name: 'Bob', age: 23 }] }` => `true`

When `context = { people: [{ name: 'Alice', age: 19 }, { name: 'Bob', age: 17 }] }` => `false`

As `key` argument is optional for simple conditions, a `some` condition could be specified as:

```ruby
  some :ages do
    greater_than_or_equal 21
  end
```

When `context = { ages: [21, 23] }` => `true`

When `context = { ages: [19, 17] }` => `false`

### dig

Digs into a Hash allowing to define conditions over nested keys.

Form: `dig :key, ... { sub-condition, ... }`

Example:
```ruby
  dig :owner, :age do
    greater_than_or_equal 21
  end
```

When `context = { owner: [{ name: 'Alice', age: 21 } }` => `true`

When `context = { owner: [{ name: 'Alice', age: 19 } }` => `false`