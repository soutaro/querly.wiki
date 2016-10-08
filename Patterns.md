# Pattern BNF

## Toplevel

* *expr*
* *expr* `[` *kind* `]` (kinded expr)
* *expr* `[!` *kind* `]` (negated kinded expr)

## expr

* `_` (any expr)
* *method* (method call, with any receiver and any args)
* *method* `(` *args* `)` (method call with any receiver)
* *expr* `.` *method* (method call with any args)
* *expr* `.` *method* `(` *args* `)` (method call)
* *number* (number literal)
* `:` *symbol* (symbol literal)
* `:` *type* `:` (any literal of *type*)
* `self` (self)
* `!` *expr*

### Examples

* `p(_)` `p` call with one argument, any receiver
* `self.p(1)` `p` call with `1`, receiver is `self` or omitted.
* `foo.bar.baz` `baz` call with receiver of `bar` call of receiver of `foo` call

## args

* *expr* `,` *args*
* *expr* `,` *kwargs*
* *expr*
* `...` `,` *kwargs*
* `...`

## kwargs

* *symbol* `:` *expr* `,` ...
* `!` *symbol* `:` *expr* `,` ...
* `...`
* `&` *expr*

## kind

* `conditional` (When expr appears in *conditional* context)
* `discarded` (When expr appears in *discarded* context)

Kind allows you to find out something like:

* `save` call but does not check its result for error recovery

*conditional* context is

* Condition of `if` construct
* Condition of loop constructs
* LHS of `&&` and `||`

```rb
# record.save is in conditional context
unless record.save
  # error recovery
end

# record.save is not in conditional context
x = record.save

# record.save is in conditional context
record.save or abort()
```

*discarded* context is where the value of the expression is completely discarded, a bit looser than *conditional*.

```rb
def f()
  # record.save is in discarded context
  foo()
  record.save()
  bar
end
```

# Testing

You can test patterns by `querly console .` command interactively.

```
Querly 0.1.0, interactive console

Commands:
  - find PATTERN   Find PATTERN from given paths
  - reload!        Reload program from paths
  - quit

Loading... ready!
> 
```

Also `querly test` will help you.
It test configuration file by checking patterns in rules against `before` and `after` examples.