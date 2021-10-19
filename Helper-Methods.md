## Helper Methods
We have provided helper methods for many common zeotap attributes
```scala
zuid()
adid()
adid(AlwaysSkewed).withNull
adid(AlwaysPresent, List("1a","1b","1c"))
adid(AlwaysUniform, RandomDataGenerator.UUID(10))
OTR()
age().withJunk
gender().withNull.withJunk

```
### Populate dataframe with `Null` and `Junk`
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