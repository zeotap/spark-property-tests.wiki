## Helper Methods

### Populate dataframe columns with `Null` and `Junk` data easily
```scala
age().withJunk
zuid().withNull
otr().withNull.withJunk
```
* `withNull` and `withJunk` are available on both `DataColumn` and `ArrayColumn`, we have excluded from `MapColumn` as null key did not make sense. 
* Reserved Junk Values available on different columns are
  * String - "junkValue", "null", "", " "
  *  All Others - MAX and MIN i.e. for Integers - Integer.MAX_VALUE and Integer.MIN_VALUE
  *  Boolean - doesn't have one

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