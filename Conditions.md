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

`attribute` is optional. If absent, the condition will be evaluated against the context itself.

### eq

Evaluates that the value of a context's attribute is equal (`#==`) to a given value.

Form: `eq <expected>, <attribute>`

Example:
```ruby
  eq 'Friday', :day_of_week
```

When `context = { day_of_week: 'Friday' }` => `true`

When `context = { day_of_week: 'Monday' }` => `false`

`attribute` is optional. If absent, the condition will be evaluated against the context itself.

### greater_than

Evaluates that the value of a context's attribute is greater than (`>`) a given value.

Form: `greater_than <expected>, <attribute>`

Example:
```ruby
  greater_than 21, :age
```

When `context = { age: 42 }` => `true`

When `context = { age: 21 }` => `false`

`attribute` is optional. If absent, the condition will be evaluated against the context itself.

### greater_than_or_equal

Evaluates that the value of a context's attribute is greater than or equal (`>=`) to a given value.

Form: `greater_than_or_equal <expected>, <attribute>`

Example:
```ruby
  greater_than_or_equal 21, :age
```

When `context = { age: 42 }` => `true`

When `context = { age: 21 }` => `true`

When `context = { age: 20 }` => `false`

`attribute` is optional. If absent, the condition will be evaluated against the context itself.

### less_than

Evaluates that the value of a context's attribute is less than (`<`) a given value.

Form: `less_than <expected>, <attribute>`

Example:
```ruby
  less_than 2_001, :year
```

When `context = { year: 1_984 }` => `true`

When `context = { year: 2_001 }` => `false`

`attribute` is optional. If absent, the condition will be evaluated against the context itself.

### less_than_or_equal

Evaluates that the value of a context's attribute is less than or equal (`<=`) to a given value.

Form: `less_than_or_equal <expected>, <attribute>`

Example:
```ruby
  less_than_or_equal 2_001, :year
```

When `context = { year: 2_001 }` => `true`

When `context = { year: 1_984 }` => `true`

When `context = { year: 2_016 }` => `false`

`attribute` is optional. If absent, the condition will be evaluated against the context itself.

### between

Evaluates that the value of a context's attribute is between (`from >= ? <= to`) two values.

Form: `between <from>, <to>,  <attribute>`

Example:
```ruby
  between 'B', 'D', :grade
```

When `context = { grade: 'C' }` => `true`

When `context = { grade: 'D' }` => `true`

When `context = { grade: 'E' }` => `false`

`attribute` is optional. If absent, the condition will be evaluated against the context itself.

### in

Evaluates that the value of a context's attribute is in (`#include?`) a given array.

Form: `in <ary>, <attribute>`

Example:
```ruby
  in ['Saturday', 'Sunday'], :day_of_week
```

When `context = { day_of_week: 'Sunday' }` => `true`

When `context = { day_of_week: 'Monday' }` => `false`

`attribute` is optional. If absent, the condition will be evaluated against the context itself.

### include

Evaluates that the value of a context's key includes (`#include?`) a given value.

Form: `include <member>, <key>`

Example:
```ruby
  include '', :day_of_week
```

When `context = { day_of_week: 'Friday' }` => `true`

When `context = { day_of_week: 'Monday' }` => `false`

`attribute` is optional. If absent, the condition will be evaluated against the context itself.

