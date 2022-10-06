# Glossary

## Own method, own const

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
