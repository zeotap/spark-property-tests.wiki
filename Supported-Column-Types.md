# `DataColumn`
`DataColumn` is equivalent to a primitive column. You can specify datatype, data-option - how to populate data and sample values as a list. The `Gen` class of scalacheck is used to generate combination of values in the dataframe columns.

If you do not want to bother much with datatype and dataoptions use these `stringColumn`, `intColumn`, `boolColumn`, `doubleColumn` and `longColumn` which internally return a DataColumn with preset values

### Datatypes Supported
```scala
final case object DString extends DataType

final case object DInteger extends DataType

final case object DBoolean extends DataType

final case object DDouble extends DataType

final case object DLong extends DataType
```
### `DataOption` - Data Generation Options
```scala
final case object AlwaysPresent extends DataOption

final case object AlwaysUniform extends DataOption

final case object AlwaysSkewed extends DataOption
```
1. Using `AlwaysPresent` one can expect any random distribution, which can be skewed or uniform. Think of it more like a default option to use
2. Using `AlwaysUniform` one can expect an approximately uniform distribution
3. Using `AlwaysSkewed` one can expect a distribution having 2 values with a frequency 6-10 times the others

We will keep adding to this list to support more use cases going forward

# `ArrayColumn`
An `ArrayColumn` can be thought of as an array of `DataColumn`. This means you can use existing/already-defined `DataColumns` to initialize the definition of an arrayColumn. 
```scala 
def arrayColumn(dataColumn: DataColumn, maxArraySize: Int = DefaultCollectionSize)
```
use `maxArraySize` to change the size of the array generated in the dataframe. system default `DefaultCollectionSize` is 120. We have tested with arraysize 10000 in local IDE and it worked fine (but then again it depends on the memory allocated to your IDE)

# `MapColumn`
A `MapColumn` can be thought of as a map of KV pair where both K and V are `DataColumn`s. This means you can use existing/already-defined `DataColumns` to initialize the definition of a mapColumn. 
```scala
def mapColumn(name: String, key: DataColumn, value: DataColumn, maxMapSize: Int = DefaultCollectionSize)
```
* provide a name that will represent the name of the column in the dataframe