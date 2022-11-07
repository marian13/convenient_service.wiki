❗❗❗**DISCLAMER**❗❗❗

This glossary makes sense only in the context of this library. Do not use it as an authoritative source for term definitions outside of [convenient_service](https://github.com/marian13/convenient_service). Thanks.

## Concern

**TODO**

## Dynamic dependencies

[Dynamic dependencies](https://github.com/marian13/convenient_service/wiki/Docs:-Dependencies#dynamic) are dependencies that can be loaded on demand by the end-user when a plugin that depends on them is required.

The lib is completely functional without them.

## Foreign service, result

A service or result that is external in the context of the current service is called _foreign_.

For example:

```ruby
class FirstService
  # ...
  def result
  end
end

class SecondService
  # ...
  def result
    first_service_result = FirstService.result
    # ...
  end
end
```

The `FirstService` is foreign in the context of the `result` method of the `SecondService`.

`SecondService` can adjust foreign service behavior in the following way:

```ruby
class SecondService
  # ...
  def result
    first_service_result = result_of(FirstService)
    # ...
  end
end
```

As a consequence, any registered middleware for `result_of` from the `SecondService` is also applied to the `FirstService` result.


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

## Method step

**TODO**

## Middleware

**TODO**

## Plugin

A plugin is a combination of concerns and middlewares in order to extend/modify/restrict the functionality of services and/or their parts. 

Actually, a plugin can be constructed only from a sole concern, or just from one middleware.

The only requirement - it must strictly follow the [Separation of Concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) principle.

Here is some example plugins:

- `assigns_attributes_in_constructor`.
- `caches_return_value`.
- `has_result_steps`.
- `raises_on_double_result`.
- `wraps_result_in_db_transaction`.

As their names state, each of them has a [Single Responsibility](https://en.wikipedia.org/wiki/Single-responsibility_principle) that is easy to understand with minimal context. 

Plugins are grouped by the [broadness of their applicability](https://ludwig.guru/s/broadness+of+applicability).

- [Common](https://github.com/marian13/convenient_service/blob/main/lib/convenient_service/common/plugins.rb) - can be applied to any type of entity, e.g: [Service, Result, Step, Internals](https://github.com/marian13/convenient_service/blob/main/lib/convenient_service/configs/standard.rb), etc.
- [Service](https://github.com/marian13/convenient_service/blob/main/lib/convenient_service/service/plugins.rb) - plugins that make sense only in the service scope.
- [Result](https://github.com/marian13/convenient_service/blob/main/lib/convenient_service/service/plugins/has_result/entities/result/plugins.rb) - same as previous, but for results.
- [Internals](https://github.com/marian13/convenient_service/blob/main/lib/convenient_service/common/plugins/has_internals/entities/internals/plugins.rb) - effect of Service, Result, Step plugins may be visible to the end-users, while Internals plugins outcome is always hidden.

Plugins may depend on other plugins.

## Static dependencies

[Static dependencies](https://github.com/marian13/convenient_service/wiki/Docs:-Dependencies#static) are dependencies that are always loaded whenever `require "convenient_service"` is called.

The lib is NOT functional without them.

## Sequence diagram

> A Sequence diagram is an interaction diagram that shows how processes operate with one another and in what order.

**Sources**:

- "[Sequence diagrams](https://mermaid-js.github.io/mermaid/#/sequenceDiagram?id=sequence-diagrams)" by [mermaid](https://mermaid-js.github.io/mermaid/#/) (a tool to create diagrams in [Markdown](https://www.markdownguide.org/)-inspired text definitions).

- "[Unified Modeling Language (UML) | Sequence Diagrams](https://www.geeksforgeeks.org/unified-modeling-language-uml-sequence-diagrams/)" by GeeksForGeeks.

- "[Explore the UML sequence diagram](https://developer.ibm.com/articles/the-sequence-diagram/)" by IBM developer.

- "[Sequence Diagram Tutorial – Complete Guide with Examples](https://creately.com/blog/diagrams/sequence-diagram-tutorial/)" by Creately.

**Examples:**

- [Convenient Service method middlewares sequence diagram](https://marian13.github.io/static_content/convenient_service/diagrams/method_middlewares_sequence_diagram.html)

## Service

**TODO**

## Step

**TODO**

## Support

_Support_ class, module, or concern is a behavior that is very similar to [util](https://github.com/marian13/convenient_service/wiki/Development:-Glossary#utils) by its nature, it also does one logical thing and should be easily extractable between projects, but it can NOT be expressed as a [pure function](https://en.wikipedia.org/wiki/Pure_function).

Check [convenient_service/lib/convenient_service/support](https://github.com/marian13/convenient_service/tree/main/lib/convenient_service/support) for examples.

## Utils

An _util_ is a [pure function](https://en.wikipedia.org/wiki/Pure_function) that [does exactly one thing](https://en.wikipedia.org/wiki/Unix_philosophy#Do_One_Thing_and_Do_It_Well).

In a general case, it should be easy to extract and reuse utils in the different projects (so they should be context-independent as well).

For example, it is a relatively common task to look for the last item in an array that matches a condition, but Ruby's [Array](https://ruby-doc.org/core-2.7.0/Array.html) and [Enumerable](https://ruby-doc.org/core-2.7.0/Enumerable.html) have no built-in methods for that.

Such a case is a great candidate for util:

```ruby
module ConvenientService
  module Utils
    module Array
      class FindLast < Support::Command
        attr_reader :array, :block

        def initialize(array, &block)
          @array = array
          @block = block
        end

        def call
          array.reverse.find(&block)
        end
      end
    end
  end
end

module ConvenientService
  module Utils
    module Array
      class << self
        def find_last(...)
          FindLast.call(...)
        end
      end
    end
  end
end

array = [1, 2, 3, 4, 5]

array.find { |item| item % 2 == 0 }
# => 2

ConvenientService::Utils::Array.find_last(array) { |item| item % 2 == 0 }
# => 4
```
