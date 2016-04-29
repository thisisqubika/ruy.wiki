### assert

Evaluates that the value of a context's attribute is truthy.

Form: `assert <attribute>`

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
