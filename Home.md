## Problem
While writing tests for Spark code, engineers tend to write a lot of boilerplate code just to create a test spark dataframe with some test data. Not only are these test sets not readable, but they also do not adhere to the Property-based testing standards. BDD has been glorified in scala and scala check but even after using the [spark-testing-base library by Holden Karau](https://github.com/holdenk/spark-testing-base), things were kind of messy and the code was all over the place as it required its own share of boilerplate. We checked out some other libraries like [spark-fast-test - Mr. Powers](https://github.com/MrPowers/spark-fast-tests) but they also not seem to meet our criteria.

## Solution
We needed a utility that would have -

🥇 less boilerplate code

🥇 easily extensible

🥇 out-of-box support for most common zeotap attributes

🥇 promote usage of Property-based tests

This utility is based on the [spark-testing-base library by Holden Karau](https://github.com/holdenk/spark-testing-base)

## Usage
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

For one Spark Dataframe
```scala
 val sparkDataFrame = SparkDataframe(
      adid(),
      dataColumn("country_preprocess", DString, AlwaysPresent, List("BRA", "CAN", "MEX", "COL", "USA", "ARG", null, " ", "", "null")),
      dataColumn("device_os", DString, AlwaysPresent, List("android", "ios", "null")).withJunk,
      dataColumn("gender", DString, AlwaysUniform, List("Male", "Female", "Other", "", "null")),
      age(),
      dataColumn("PersonIncome_preprocess", DInteger, AlwaysSkewed, List("3455", "5600", "4500"))
)
implicit val sc=spark
val df = sparkDataFrame.getOne()
df.get.show()

+------------------------------------+------------------+---------+------+---+-----------------------+
|adid                                |country_preprocess|device_os|gender|age|PersonIncome_preprocess|
+------------------------------------+------------------+---------+------+---+-----------------------+
|a4d38240-9df5-4651-93da-d098260678c8|                  |null     |Other |98 |3455                   |
|3dc59790-3c97-458d-9a3f-4586c6aa9afb|MEX               |         |Male  |22 |5600                   |
|5e9a507e-ffaa-4ab9-8662-5adf58c8a1fc|CAN               |null     |null  |23 |4500                   |
|710fa030-51a2-4083-9f0c-c7cb9fd5c6fd|                  |         |null  |98 |3455                   |
|cd34b062-858c-4ec0-99dd-21787fbb5fff|CAN               |null     |Male  |56 |4500                   |
|b5673d48-75cc-41b1-811a-c06d954db352|COL               |android  |Female|34 |4500                   |
|f5fd533b-6215-4709-b0c9-2c207d68f115|MEX               |null     |null  |50 |4500                   |
|c09f8380-5366-4c1e-9ac0-2b3fce149119|MEX               |         |Female|12 |4500                   |
|bfd83eca-68e4-49b6-9cfc-eb8a0442d889|ARG               |ios      |null  |28 |4500                   |
|5e9a507e-ffaa-4ab9-8662-5adf58c8a1fc|null              |ios      |Other |12 |4500                   |
|9d7eb68a-94ea-438a-a55d-94ee11834a65|USA               |junkValue|null  |37 |5600                   |
|710fa030-51a2-4083-9f0c-c7cb9fd5c6fd|ARG               |ios      |Male  |41 |5600                   |
|cd34b062-858c-4ec0-99dd-21787fbb5fff|MEX               |android  |      |97 |5600                   |
|7f298550-d50b-44bb-a147-7598242f9cf7|CAN               |null     |Other |18 |5600                   |
|9fcc1ac8-5320-40f6-9736-ab606e561b6e|                  |null     |Female|12 |5600                   |
|e64efe2c-17b2-4dbf-b4c1-5bf38673e08c|MEX               |ios      |null  |28 |4500                   |
|3dc59790-3c97-458d-9a3f-4586c6aa9afb|ARG               |         |      |23 |3455                   |
|ca2bb12a-87f8-4256-8446-d601c5e0360d|USA               |null     |null  |22 |3455                   |
|9fcc1ac8-5320-40f6-9736-ab606e561b6e|null              |junkValue|Other |68 |4500                   |
|9fcc1ac8-5320-40f6-9736-ab606e561b6e|                  |ios      |Male  |41 |4500                   |
+------------------------------------+------------------+---------+------+---+-----------------------+
```

For obtaining a generator in order to write property-based tests
```scala
 forAll(dataColumns.getArbitraryGenerator(), configParams = minSize(1), minSuccessful(60)) {
      df =>
           // Write your tests here
```

You can also get the full blown schema without the instantiated dataframe
```scala
 val sparkDataFrame = SparkDataframe(
      zuid(),
      dataColumn("gender", DString, AlwaysPresent, List("male", "female")),
      dataColumn("age", DInteger, AlwaysPresent, List("24", "25")))

println(sparkDataFrame.getSchema())
// StructType(StructField(zuid,StringType,true), 
// StructField(gender,StringType,true), 
// StructField(age,IntegerType,true))
```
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