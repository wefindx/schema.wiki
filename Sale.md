# test
```yaml
a: price#EUR|to.decimal
b: timestamp#date|to.unixtime
c:
- '*': contributions
  x:
    '*': origins
    y: account#IBAN|to.string
  z: company#name|to.string
```