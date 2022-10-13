❗❗❗**DISCLAMER**❗❗❗

This glossary makes sense only in the context of this library. Do not use it as an authoritative source for term definitions outside of [convenient_service](https://github.com/marian13/convenient_service). Thanks.

## Own method, own const

_Own method or const_ means a method or const that is defined directly in the caller class. For example:

```ruby
##
# cd convenient_service
# task playground
#

module A
  FOO = :foo

  module B
    BAR = :bar
  end
end

ConvenientService::Utils::Module::GetOwnConst.call(A::B, :FOO)
# nil, since FOO is defined in A, not in B

ConvenientService::Utils::Module::GetOwnConst.call(A::B, :BAR)
# :bar (value of A::B::BAR), since BAR is defined directly in B
```

## Static dependencies

[Static dependencies](https://github.com/marian13/convenient_service/wiki/Docs:-Dependencies#static) are dependencies that are always loaded whenever `require "convenient_service"` is called. The lib is not functional without them.
