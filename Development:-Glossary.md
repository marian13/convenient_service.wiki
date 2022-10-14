❗❗❗**DISCLAMER**❗❗❗

This glossary makes sense only in the context of this library. Do not use it as an authoritative source for term definitions outside of [convenient_service](https://github.com/marian13/convenient_service). Thanks.

## Dynamic dependencies

[Dynamic dependencies](https://github.com/marian13/convenient_service/wiki/Docs:-Dependencies#dynamic) are dependencies that can be loaded on demand by the end-user when a plugin that depends on them is required. 

The lib is completely functional without them.

## Own method, own const

_Own method or const_ means a method or const that is defined directly in the caller class. For example:

```ruby
##
# @example Open an interactive Ruby console with already loaded `convenient_service`:
#   cd convenient_service
#   task playground
#
module A
  FOO = :foo

  module B
    BAR = :bar
  end
end

ConvenientService::Utils::Module.get_own_const(A::B, :FOO)
# nil, since FOO is defined in A, not in B

ConvenientService::Utils::Module.get_own_const(A::B, :BAR)
# :bar (value of A::B::BAR), since BAR is defined directly in B
```

## Static dependencies

[Static dependencies](https://github.com/marian13/convenient_service/wiki/Docs:-Dependencies#static) are dependencies that are always loaded whenever `require "convenient_service"` is called.

The lib is NOT functional without them.

## Utils

An _util_ is a [pure function](https://en.wikipedia.org/wiki/Pure_function) that does exactly one thing.

In a general case, util can be easily extracted and reused in different projects.

