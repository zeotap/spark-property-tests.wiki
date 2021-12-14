# `DataColumn`

### Datatypes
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

# `MapColumn`