### Wrap user-visible internal instance variables, methods, and arguments with double underscores

That is needed to avoid possible [naming overlaps](https://github.com/rubocop/ruby-style-guide#prefer-__send__). 

For example, `@config` was [renamed](https://github.com/marian13/convenient_service/commit/8627e09c1a0f86741e4e606f8a310791e634f32f) to `@__config__` since it is end-user-facing.

### Add logs to the most vital (but not trivial to reverse engineer) parts of the library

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
