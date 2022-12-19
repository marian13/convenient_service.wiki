## Do NOT pollute interfaces of user-facing classes by extra methods

For example, it is sound pretty reasonable to extract `@__config__ ||= Entities::Config.new(klass: self)` into `def config` method.

Prefer to do so almost all the time.

But when a class/module is user-visible, create additional methods only when you expect the end user to utilize them.

```ruby
module ConvenientService
  module Core
    module ClassMethods
      def concerns(...)
        (@__config__ ||= Entities::Config.new(klass: self)).concerns(...)
      end

      def middlewares(...)
        (@__config__ ||= Entities::Config.new(klass: self)).middlewares(...)
      end
      
      # ...
    end
  end
end
```

See [Wrap user-visible internal instance variables](https://github.com/marian13/convenient_service/wiki/Contribution:-Style-Guide#wrap-user-visible-internal-instance-variables-methods-and-arguments-with-double-underscores).

## Document method signatures

Use [YARD tags](https://rubydoc.info/gems/yard/file/docs/Tags.md). For example:

```ruby
##
# @param method_name [Symbol, String]
# @param include_private [Boolean]
# @return [Boolean]
#
def respond_to_missing?(method_name, include_private = false)
  return true if singleton_class.method_defined?(method_name)

  # ... 
end
```

```ruby
##
# @param args [Array]
# @param kwargs [Hash]
# @param block [Proc]
# @return [Object] Can be any type.
#
def next(*args, **kwargs, &block)
  @stack.call(@env.merge(args: args, kwargs: kwargs, block: block))
end
```

```ruby
##
# @return [Array]
# @raise [ConvenientService::Utils::Array::Errors::NonIntegerIndex]
#
def call
  ensure_valid_overrides!

  # ...
end
```

## Wrap user-visible internal instance variables, methods, and arguments with double underscores

That is needed to avoid possible [naming overlaps](https://github.com/rubocop/ruby-style-guide#prefer-__send__). 

For example, `@config` was [renamed](https://github.com/marian13/convenient_service/commit/8627e09c1a0f86741e4e606f8a310791e634f32f) to `@__config__` since it is end-user-facing.

## Add logs to the most vital (but not trivial to reverse engineer) parts of the library

Config commitment is a good example:

```ruby
ConvenientService.logger.debug { "[Core] Committed config for `#{self.class}` | Triggered by `method_missing` | Method: `##{method}`" }
```

```ruby
ConvenientService.logger.debug { "[Core] Committed config for `#{self}` | Triggered by `method_missing` | Method: `.#{method}`" }
```

```ruby
ConvenientService.logger.debug { "[Core] Committed config for `#{self}` | Triggered by `.commit_config!`"
```

## Always try to decrease the amount of the `if` statements, especially in runtime.

For example, the following techniques may help:

### Consistent return values

| Happy path | Unhappy path | Examples |
| - | - | - |
| Hash | `{}` (empty hash) | 
| Array | `[]` (empty array) |
| String | `""` (empty string) |
| Object | Empty object |
| Object | NilObject |
  
**Sources:**

- [The Anti-IF Campaign](https://francescocirillo.com/products/the-anti-if-campaign).
- [Rails Refactoring Example: Introduce Null Object](https://thoughtbot.com/blog/rails-refactoring-example-introduce-null-object)
