# Glossary

❗❗❗**DISCLAMER**❗❗❗

This glossary makes sense only in the context of this library. Do not use it as an authoritative source for term definitions outside of [convenient_service](https://github.com/marian13/convenient_service). Thanks.

## Own method, own const

Own method or const means a method or const that is defined directly in the caller class. For example

```ruby
module Test
end

Test.const_get(:File)
# => File, from Ruby Core.

ConvenientService::Utils::Module::GetOwnConst.call(Test, :File)
# => nil, not File from Ruby Core.

module Test
  class File
  end
end

Test.const_get(:File)
# => Test::File

ConvenientService::Utils::Module::GetOwnConst.call(Test, :File)
# => Test::File
```
