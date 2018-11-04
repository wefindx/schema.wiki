```yaml
aliases:
  en: ['example']
  cn: ['例子']
  lt: ['pavyzdys']
```

# test1
```yaml
{'field1': {'*': '_:username#string'}, 'field2': {'*': '_:properties', 'field3': {'*': '_:age#float-years'}}, '*': '_:user'}
```

# test2
```yaml
field1: {'*': '_:username#string'}
field2:
  '*': _:properties
  properties:
    '*': _:properties
    field3: {'*': '_:age#float'}
```