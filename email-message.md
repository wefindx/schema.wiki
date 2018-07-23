```yaml
aliases:
    en:
        - email letter
    lt:
        - el. laiškas
    cn:
        - 电邮邮件
    ru:
        - Эл. почта
descriptions:
    en: an e-mail message
```

## rfc 2822
```yaml
# clients=indb.Csv
"*": _:email-message#rfc-2822
0:
  "*": _:title#bytes
```

## gmail 1.0
```yaml
# clients=indb.Csv
"_:extends": _:email-message#rfc-2822
"*": _:email-message#gmail-10
1:
  "*": _:body-text#bytes
```