## Core Module of Entity Instantiator

![Maven Central Version](https://img.shields.io/maven-central/v/io.github.yyytir777/entity-instantiator-core)

The Core Module provides the foundation of Entity Instantiator —
responsible for generating primitive, numeric, datetime, and custom data types through the GeneratorFactory.


### GeneratorFactory
`GeneratorFactory` is the main entry point for retrieving built-in generators.
- Instance methods (as~) are provided for quickly obtaining commonly used data generators.
  - Static methods are provided for register and clear Generators. 

    
#### Instance Factory Methods
| Method             | Return Type             |
|--------------------|-------------------------|
| asBoolean()        | BooleanGenerator        |
| asByte()           | ByteGenerator           |
| asShort()          | ShortGenerator          |
| asInteger()        | IntegerGenerator        |
| asLong()           | LongGenerator           |
| asFloat()          | FloatGenerator          |
| asDouble()         | DoubleGenerator         |
| asCharacter()      | CharacterGenerator      |
| asString()         | StringGenerator         |
| asBigInteger()     | BigIntegerGenerator     |
| asBigDecimal()     | BigDecimalGenerator     |
| asDateTime()       | DateTimeGenerator       |
| asLegacyDate()     | LegacyDateGenerator     |
| asSqlDate()        | SqlDateGenerator        |
| asByteArray()      | ByteArrayGenerator      |
| asCharacterArray() | CharacterArrayGenerator |
| asRegex()          | RegexGenerator          |
| asName()           | NameGenerator           |
| asEmail()          | EmailGenerator          |
| asLoremIpsum()     | LoremIpsumGenerator     |
| asCountry()        | CountryGenerator        |
| asPhoneNumber()    | PhoneNumberGenerator    |
| asNetworkAddress() | NetworkAddressGenerator |
| asDate()           | DateGenerator           |


#### Static Factory Methods
| Method                                               | Return Type  | Description                                                                       |
|------------------------------------------------------|--------------|-----------------------------------------------------------------------------------|
| putGenerator(T generator)                            | void         | Registers generator.                                                              |
| putGenerator(String key, String path, Class<T> type) | void         | Registers generator by key, path, and type.                                       |
| getGenerator(key)                                    | Generator<T> | Returns the registered generator by key.                                          |
| getGenerator(String key, String path, Class<T> type) | Generator<T> | Returns the registered generator. if not present, creates and  registers new one. |
| getGeneratorNames()                                  | List<String> | Returns a list of all registered generator keys.                                  |
| clearAllRegistrableGenerator()                       | void         | Clears all registered generators, keeping build-in ones intact.                   |
| clearRegistrableGenerator(String key)                | void         | Clears the registered generator associated with the specified key                 |
| existsRegistrableGenerators(String key)              | Boolean      | Checks if a generator with the given key exists.                                  |


### BooleanGenerator
| Method  | Return Type | Description                 |
|---------|-------------|-----------------------------|
| get()   | Boolean     | Returns `true` or `false`   |


### ByteGenerator
| Method                      | Return Type | Description                                               |
|-----------------------------|-------------|-----------------------------------------------------------|
| get()                       | Byte        | Returns a random byte within the full byte range          |
| getByte()                   | Byte        | Returns a random byte within the full byte range          |
| getByte(Byte min, Byte max) | Byte        | Returns a random byte value within the range [min, max]   |
| getEvenByte()               | Byte        | Returns a random even byte                                |
| getOddByte()                | Byte        | Returns a random odd byte                                 |
| getPositiveByte()           | Byte        | Returns a random positive byte                            |
| getNegativeByte()           | Byte        | Returns a random negative byte                            |
| pickFrom(List<Byte> list))  | Byte        | Picks a random byte from the given list                   |
| pickFrom(Byte[] array)      | Byte        | Picks a random byte from the given array                  |


### ShortGenerator
| Method                         | Return Type  | Description                                               |
|--------------------------------|--------------|-----------------------------------------------------------|
| get()                          | Short        | Returns a random short within the full short range        |
| getShort()                     | Short        | Returns a random short within the full short range        |
| getShort(Short min, Short max) | Short        | Returns a random short value within the range [min, max]  |
| getEvenShort()                 | Short        | Returns a random even short                               |
| getOddShort()                  | Short        | Returns a random odd short                                |
| getPositiveShort()             | Short        | Returns a random positive short                           |
| getNegativeShort()             | Short        | Returns a random negative short                           |
| pickFrom(List<Short> list))    | Short        | Picks a random short from the given list                  |
| pickFrom(Short[] array)        | Short        | Picks a random short from the given array                 |


### IntegerGenerator
| Method                               | Return Type | Description                                                |
|--------------------------------------|-------------|------------------------------------------------------------|
| get()                                | Integer     | Returns a random integer within the full integer range     |
| getInteger()                         | Integer     | Returns a random integer within the full integer range     |
| getInteger(Integer min, Integer max) | Integer     | Returns a random integer value within the range [min, max] |
| getNextInteger(Integer n)            | Integer     | Returns a random integer value within the range [0, n]     |
| getEvenInteger()                     | Integer     | Returns a random even integer                              |
| getOddInteger()                      | Integer     | Returns a random odd integer                               |
| getPositiveInteger()                 | Integer     | Returns a random positive integer                          |
| getNegativeInteger()                 | Integer     | Returns a random negative integer                          |
| pickFrom(List<Integer> list)         | Integer     | Picks a random integer from the given list                 |
| pickFrom(Integer[] array)            | Integer     | Picks a random integer form the given array                |


### LongGenerator
| Method                      | Return Type | Description                                             |
|-----------------------------|-------------|---------------------------------------------------------|
| get()                       | Long        | Returns a random long within the full long range        |
| getLong()                   | Long        | Returns a random long within the full long range        |
| getLong(Long min, Long max) | Long        | Returns a random long value within the range [min, max] |
| getNextLong(Long n)         | Long        | Returns a random long value within the range [0, n]     |
| getEvenLong()               | Long        | Returns a random even long                              |
| getOddLong()                | Long        | Returns a random odd long                               |
| getPositiveLong()           | Long        | Returns a random positive long                          |
| getNegativeLong()           | Long        | Returns a random negative long                          |
| pickFrom(List<Long> list)   | Long        | Picks a random long from the given list                 |
| pickFrom(Long[] array)      | Long        | Picks a random long form the given array                |


### FloatGenerator
| Method                         | Return Type | Description                                              |
|--------------------------------|-------------|----------------------------------------------------------|
| get()                          | Float       | Returns a random float within the full float range       |
| getFloat()                     | Float       | Returns a random float within the full float range       |
| getFloat(Float min, Float max) | Float       | Returns a random float value within the range [min, max] |
| getPositiveFloat()             | Float       | Returns a random positive float                          |
| getNegativeFloat()             | Float       | Returns a random negative float                          |
| pickFrom(List<Float> list)     | Float       | Picks a random float from the given list                 |
| pickFrom(Float[] array)        | Float       | Picks a random float from the given array                |



### DoubleGenerator
| Method                            | Return Type | Description                                                |
|-----------------------------------|-------------|------------------------------------------------------------|
| get()                             | Double      | Returns a random double within the full double range       |
| getDouble()                       | Double      | Returns a random double within the full double range       |
| getDouble(Double min, Double max) | Double      | Returns a random double value within the range [min, max]  |
| getPositiveDouble()               | Double      | Returns a random positive double                           |
| getNegativeDouble()               | Double      | Returns a random negative double                           |
| pickFrom(List<Double> list)       | Double      | Picks a random double from the given list                  |
| pickFrom(Double[] array)          | Double      | Picks a random double from the given array                 |


### CharacterGenerator
| Method                                     | Return Type | Description                                             |
|--------------------------------------------|-------------|---------------------------------------------------------|
| get()                                      | Character   | Returns a random char English alphabet                  |
| getCharacter(Locale locale)                | Character   | Returns a random char based on the given locale         |
| getCharacter()                             | Character   | Returns a random char English alphabet                  |
| getCharacter(Character min, Character max) | Character   | Returns a random char value within the range [min, max] |
| getCharacter(String input)                 | Character   | Picks a random char from the given string               |
| pickFrom(List<Character> list)             | Character   | Picks a random char from the given list                 |
| pickFrom(Character[] array)                | Character   | Picks a random char from the given array                |
| getCharacterNotIn(Set<Character> set)      | Character   | Picks a random char not contained in the given set      |


### StringGenerator
| Method                          | Return Type | Description                                                            |
|---------------------------------|-------------|------------------------------------------------------------------------|
| get()                           | String      | Returns a random string length follows a Gaussian distribution         |
| get(int length)                 | String      | Returns a random string length with the specified fixed length         |
| get(int min, int max)           | String      | Returns a random string length within the range [min, max]             |
| getUpTo(int max)                | String      | Returns a random string of length up to max                            |
| getAllCharacter(Char a, Char b) | String      | Returns a string containing all characters in the Unicode range [a, b] |


### BigIntegerGenerator
| Method                              | Return Type | Description                                                       |
|-------------------------------------|-------------|-------------------------------------------------------------------|
| get()                               | BigInteger  | Returns a random BigInteger with a default bit length of 64 bits  |
| get(BigInteger min, BigInteger max) | BigInteger  | Returns a random BigInteger within the specified range [min, max] |
| getWithBitLength()                  | BigInteger  | Returns a random BigInteger with the specified bit length         |


### BigDecimalGenerator
| Method                                         | Return Type | Description                                                         |
|------------------------------------------------|-------------|---------------------------------------------------------------------|
| get()                                          | BigDecimal  | Returns a random BigDecimal value within the range [0,1)            |
| get(int scale)                                 | BigDecimal  | Returns a random BigDecimal with the given scale                    |
| get(BigDecimal min, BigDecimal max, int scale) | BigDecimal  | Returns a random BigDecimal value within the range [min, max]       |
| getWithBitLength(int bitLength, int scale)     | BigDecimal  | Returns a random BigDecimal with the specified bit length and scale |


### DateTimeGenerator
| Method              | Return Type    | Description                                             |
|---------------------|----------------|---------------------------------------------------------|
| get()               | Temporal       | Returns a random value of java.time.LocalDateTime.now() |
| get(Class<T> type)  | T              | Returns a random value of the java.time type            |
| getLocalDate()      | LocalDate      | Returns a random value of java.time.LocalDate           |
| getLocalTime()      | LocalTime      | Returns a random value of java.time.LocalTime           |
| getLocalDateTime()  | LocalDateTime  | Returns a random value of java.time.LocalDateTime       |
| getOffsetTime()     | OffsetTime     | Returns a random value of java.time.OffsetTime          |
| getOffsetDateTime() | OffsetDateTime | Returns a random value of java.time.OffsetDateTime      |
| getInstant()        | Instant        | Returns a random value of java.time.Instant             |


### LegacyGenerator
| Method             | Return Type        | Description                                                              |
|--------------------|--------------------|--------------------------------------------------------------------------|
| get()              | java.util.Date     | Returns a random value of the java.util.Date(System.currentTimeMillis()) |
| get(Class<T> type) | T                  | Returns a random value of the java.util type                             |
| getDate()          | java.util.Date     | Returns a random value of the java.util.Date                             |
| getCalendar()      | java.util.Calendar | Returns a random value of the java.util.Calendar                         |


### SqlDateGenerator
| Method             | Return Type        | Description                                                              |
|--------------------|--------------------|--------------------------------------------------------------------------|
| get()              | java.sql.Date      | Returns a random value of the java.sql.Date(System.currentTimeMillis())  |
| get(Class<T> type) | T                  | Returns a random value of the java.sql type                              |
| getDate()          | java.sql.Date      | Returns a random value of the java.sql.Date                              |
| getTime()          | java.sql.Time      | Returns a random value of the java.sql.Time                              |
| getTimestamp()     | java.sql.Timestamp | Returns a random value of the java.sql.Timestamp                         |


### ByteArrayGenerator
| Method              | Return Type | Description                                             |
|---------------------|-------------|---------------------------------------------------------|
| get()               | byte[]      | Returns a random byte array with a default length of 10 |
| get(int length)     | byte[]      | Returns a random byte array with the specified length   |
| getByte()           | Byte[       | Returns a random Byte array with a default length of 10 |
| getByte(int length) | Byte[]      | Returns a random Byte array with the specified length   |


### CharacterArrayGenerator
| Method                   | Return Type | Description                                                  |
|--------------------------|-------------|--------------------------------------------------------------|
| get()                    | char[]      | Returns a random char array with a default length of 10      |
| get(int length)          | char[]      | Returns a random char array with the specified length        |
| getCharacter()           | Character[] | Returns a random Character array with a default length of 10 |
| getCharacter(int length) | Character[] | Returns a random Character array with the specified length   |


### RegexGenerator
| Method            | Return Type | Description                                                               |
|-------------------|-------------|---------------------------------------------------------------------------|
| get()             | String      | Throws UnsupportedOperationException()                                    |
| get(String regex) | String      | Returns a random string that matches the given regular expression pattern |



### RandomProvider
RandomProvider is an essential component for random value generation.
All generators rely on the random numbers supplied by RandomProvider to produce random outputs.
It uses ThreadLocalRandom, a thread-safe implementation, as the default source of randomness.