# Static

_Static dependencies_ are dependencies that are always loaded whenever `require "convenient_service"` is called.

The lib is not functional without them.

## Built-in (Ruby standard library)

| | | |
| - | - | - |
| OpenStruct | [GitHub](https://github.com/ruby/ostruct) | [Docs](https://ruby-doc.org/stdlib-2.7.0/libdoc/ostruct/rdoc/OpenStruct.html) |
| Forwardable | [GitHub](https://github.com/ruby/forwardable) | [Docs](https://ruby-doc.org/stdlib-2.7.0/libdoc/forwardable/rdoc/Forwardable.html) |
| Logger | [GitHub](https://github.com/ruby/logger) | [Docs](https://ruby-doc.org/stdlib-2.7.0/libdoc/logger/rdoc/Logger.html) |
| Singleton | [GitHub](https://github.com/ruby/singleton) | [Docs](https://ruby-doc.org/stdlib-2.7.0/libdoc/singleton/rdoc/Singleton.html) |

## Extractions

| | | |
| - | - | - |
| ActiveSupport::Concern | [GitHub](https://github.com/rails/rails/blob/v7.0.3.1/activesupport/lib/active_support/concern.rb) | [Docs](https://api.rubyonrails.org/v7.0.3/classes/ActiveSupport/Concern.html) |
| ruby-middleware | [GitHub](https://github.com/Ibsciss/ruby-middleware/tree/v0.4.2) | [Docs](https://github.com/Ibsciss/ruby-middleware/tree/v0.4.2#middleware) |

# Dynamic

_Dynamic dependencies_ are loaded on demand, for example, when a plugin that depends on them is required:

```ruby
##
# Loads the plugin + "active_model".
#
ConvenientService::Dependencies.require_assigns_attributes_in_constructor_using_active_model_attribute_assignment
```

It is a decision left to the end-user whether to require them or not.

They do NOT affect internal library behavior.

## Built-in (Ruby standard library)

| | | |
| - | - | - |
| Tempfile | [GitHub](https://github.com/ruby/tempfile) | [Docs](https://ruby-doc.org/stdlib-2.7.0/libdoc/tempfile/rdoc/Tempfile.html) |

## Extractions

| | | |
| - | - | - |
| Byebug syntax highlighting | [GitHub Gist](https://gist.github.com/marian13/5dade20a431d7254db30e543167058ce) | [Docs](https://gist.github.com/marian13/5dade20a431d7254db30e543167058ce#byebug-syntax-highlighting-works-for-v1000-and-higher) |

## External dependencies

| | | |
| - | - | - |
| Active Model | [GitHub](https://github.com/rails/rails/tree/main/activemodel) | [Docs](https://api.rubyonrails.org/classes/ActiveModel/Model.html) |
| dry-initializer | [GitHub](https://github.com/dry-rb/dry-initializer) | [Docs](https://dry-rb.org/gems/dry-initializer/3.0/) |
| dry-validation | [GitHub](https://github.com/dry-rb/dry-validation) | [Docs](https://dry-rb.org/gems/dry-validation/1.8/) |
| Awesome Print | [GitHub](https://github.com/awesome-print/awesome_print) | [Docs](https://github.com/awesome-print/awesome_print#usage) |
| Byebug | [GitHub](https://github.com/deivid-rodriguez/byebug) | [Docs](https://github.com/deivid-rodriguez/byebug/blob/master/GUIDE.md) |
| Paint | [GitHub](https://github.com/janlelis/paint) | [Docs](https://github.com/janlelis/paint#usage) |
| Rouge | [GitHub](https://github.com/rouge-ruby/rouge) | [Docs](https://github.com/rouge-ruby/rouge#usage) |
| method_source | [GitHub](https://github.com/banister/method_source) | [Docs](https://github.com/banister/method_source#example-display-method-source) |
| Ruby/ProgressBar | [GitHub](https://github.com/jfelchner/ruby-progressbar) | [Docs](https://github.com/jfelchner/ruby-progressbar/wiki) |

---

**NOTE:** The current state of dependencies of [convenient_service](https://github.com/marian13/convenient_service) can be found at [convenient_service.gemspec](https://github.com/marian13/convenient_service/blob/main/convenient_service.gemspec) and [lib/convenient_service/dependencies.rb](https://github.com/marian13/convenient_service/blob/main/lib/convenient_service/dependencies.rb).



