## Helper Methods

### Populate dataframe columns with `Null` and `Junk` easily
```scala
age().withJunk
zuid().withNull
otr().withNull.withJunk
```
### Convert - `to` and `fro`
```scala
age()
age().asString()
```

### `RandomDataGenerator`
This util class has random data generator functions and can be used along with `dataColumn()`s
```scala
RandomDataGenerator.OTR(10)  // takes size as parameter
RandomDataGenerator.UUID(30) // takes size as parameter
RandomDataGenerator.IAB(20)  // takes size as parameter
```