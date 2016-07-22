Create a rule:
``` ruby
gifter = Ruy::Rule.new
```

Define conditions for the rule:
``` ruby
gifter.eq :friday, :day_of_week

gifter.outcome 8 do
  greater_than_or_equal 300, :amount
end

gifter.fallback 0
```

Alternatively, as a DSL:
``` ruby
gifter.instance_exec do
  eq :friday, :day_of_week

  outcome 8 do
    greater_than_or_equal 300, :amount
  end
  
  fallback 0
end
 ```

Build a context `Hash`:
``` ruby
context = { day_of_week: :friday, amount: 314 }
```

Evaluate the rule:
``` ruby
gifter.call(context)
# => 8
```

`gifter.to_s` will produce a DSL for the rule:
```
eq :friday, :day_of_week

outcome 8 do
  greater_than_or_equal 300, :amount
end

fallback 0
```