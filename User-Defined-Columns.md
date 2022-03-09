# DColumn
This is the main interface to implement if you want a custom column of any type and which the library doesn't support. `MapColumn`, `ArrayColumn` and `DataColumn` - all implement the same interface

# User Defined Column - Example

This can be found under the `com.zeotap.utility.spark.example` package. Two cases can arise

## 1. When you can create a reusable column just by using the existing `DataColumn`, `ArrayColumn` or `MapColumn`
```scala
final val AGE = dataColumn("age", DInteger, AlwaysPresent, RandomDataGenerator.age(20, 12, 100))
final val TIMESTAMP = dataColumn("timestamp", DLong, AlwaysPresent, RandomDataGenerator.timestamp(20))

```
Feel free to create your own reusable columns by following the examples provided in classes `UserDefinedColumns` and `ColumnConstants`.
This can serve as helper methods for many common attributes that are frequently reused in your data/project/organization

## 2. When the provided column type does not suffice your requirements and you want to create a new custom column type.

In this case you will have to implement the interface/trait `DColumn`

An example can be found under class name `CookieArrayColumn` under the same package which represent an array of structs
```scala
case class CookieArrayColumn(name: String, idType: DataColumn,
                             idValue: DataColumn, maxSize: Int) extends DColumn {

  override def generateSchema: StructField = StructField(name,
    ArrayType(new StructType().add("id_type", StringType).add("id_value", StringType)))

  override def getName: String = name

  override def dataGenerator[A]: Gen[A] = {
    val arrayGen = for {
      k <- idType.dataGenerator[String]
      v <- idValue.dataGenerator[String]
    } yield Row(k, v)
    Gen.containerOfN[Array, Row](maxSize, arrayGen)
  }.asInstanceOf[Gen[A]]
}

object CookieArrayColumn {
  def cookieArrayColumn(name: String = "_cookieArray", maxSize: Int = 5)
  = CookieArrayColumn(name, ID_TYPE, ColumnConstants.ADID.copy(name = "id_value"), maxSize)
}
```