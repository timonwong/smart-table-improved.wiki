The `sti-table` directive provide extensions for the Smart Table components, which means, you **HAVE TO** use `sti-talbe` in conjunction with `st-table` directive:

```javascript
<table st-table="xxx" sti-table>...</table>
```

### Attributes

| option | description | value | default |
|---|---|---|---|
|`default-sort`|A sort key which can be specified to sort the table initially by|string||
|`default-sort-reverse`|Whether to sort reversely with `default-sort` attribute|boolean|false|

### Default sort

See [Demo](http://embed.plnkr.co/1h5ranu9O7pf7iAT4J2F/)
