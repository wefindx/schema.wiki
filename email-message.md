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

## gmail 1.0
```yaml
# clients=indb.Csv
"*": _:email-message#gmail-10
0:
  "*": _:title#bytes
1:
  "*": _:body-text#bytes
```