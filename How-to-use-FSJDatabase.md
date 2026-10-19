# The basics

## Configuring and Initializing

>[!NOTE]
>It is highly recommended to check out the [FSJDatabaseConfiguration](https://github.com/snugdoug/FSJDatabase/blob/master/src/main/java/com/snugdoug/fsjdatabase/data/FSJDatabaseConfiguration.java) class to see all your options!

The code below shows initialization and configuration:
```java
// Configuring, MUST be before the init call so it auto-detects it.
// Characters such as /,\, etc., aren't allowed.
FSJDatabaseConfiguration fsjdbConfig = new FSJDatabaseConfiguration().build("FSJDB_TestingDB");

// Initialize fsjdb
FSJDatabaseInitializer fsjdb = new FSJDatabaseInitializer(ExampleClass.class);
```
Creating a data manager, FSJDatabase must be initialized to create it or it will throw a RuntimeException:
```java
JDataManager dm = new JDataManager();
```
Creating a legacy data manager, fsjdb must be initialized to create it or it will throw a RuntimeException:
```java
DataManager data = new DataManager();
```
## Creating a table
```java
import com.snugdoug.fsjdatabase.annotation.Column;
import com.snugdoug.fsjdatabase.annotation.Id;
import com.snugdoug.fsjdatabase.annotation.Table;

// Create the table
// You can also replace @Table with @FreeTable, free tables allow you to put anything into a table, without the need for columns except id field.
@Table
public class TableNumberOne {

    // Create columns
    @Column(name = "firstName")
    String firstName;

    @Column(name = "lastName")
    String lastName;

    @Column(name = "email")
    String email;
    
    // Create the id field and tell fsjdatabase if this table should use auto incrementing
    @Id(autoIncrement = true)
    String id;

}
```
# All CRUD examples ([NewExampleClass](https://github.com/snugdoug/FSJDatabase/blob/master/src/main/java/com/snugdoug/fsjdatabase/data/JDataManager.java))
This portion uses snippets from NewExampleClass linked above!
>[!NOTE]
> When you see SemiClass in JDataManager, it is very likely for it to accept a **Class** too!
## Adding to a table
Methods: 
* ```addToTable(SemiClass table, LinkedHashMap<Object, Object> dataToAdd)```

To add to a table, it is simple. You call the **addToTable** method in JDataManager:
```java
LinkedHashMap<Object, Object> dataTest1 = new LinkedHashMap<>();
dataTest1.put("firstName", "Alice");
dataTest1.put("lastName", "Smith");
dataTest1.put("email", "alice@fakegmail.com");

// Creating FREE TABLE data
LinkedHashMap<Object, Object> freeTableTestData = new LinkedHashMap<>();
freeTableTestData.put("firstName", "Alice");
freeTableTestData.put("lastName", "Smith");
freeTableTestData.put("email", "alice@fakegmail.com");
freeTableTestData.put("phone", "phone_number");
freeTableTestData.put("phone_model", "phone_model");
freeTableTestData.put("phone_model2", "phone_model");
freeTableTestData.put("phone_model3", "phone_model");



// Testing without auto increment
LinkedHashMap<Object, Object> noAutoIncrementData = new LinkedHashMap<>();
noAutoIncrementData.put("firstName", "Alice");
noAutoIncrementData.put("lastName", "Smith");
noAutoIncrementData.put("email", "alice@fakegmail.com");
noAutoIncrementData.put("id", "1"); // No 100% confirmation that it works with integers, feel free to give it a try though!

try {
    dm.addToTable(TableNumberOne.class, dataTest1); // With Auto Incrementing
} catch (IOException e) {
    Logger.error("Failed to add data to TableNumberOne.\n" + e);
}

try {
    dm.addToTable(TableNumberTwo.class, noAutoIncrementData); // Without Auto Incrementing
} catch (IOException e) {
    Logger.error("Failed to add data to TableNumberTwo.\n" + e);
}
try {
    dm.addToTable(TableNumberThree.class, freeTableTestData); // Free Table
} catch (IOException e) {
    Logger.error("Failed to add data to TableNumberThree.\n" + e);
}

```
## Updating data
Methods:
* ```updateValueById(SemiClass table, int id, Object key, Object value)```
* ```updateValueContaining(SemiClass table, Object key, Object value, Object newValue)```
* ```updateById(SemiClass table, LinkedHashMap<Object, Object> data)```
* ```updateContaining(SemiClass table, LinkedHashMap<Object, Object> searchData,  LinkedHashMap<Object, Object> data)```
```java
// value by id
dm.updateValueById(TableNumberOne.class, 1, "firstName", "Jim");
dm.updateValueById(TableNumberOne.class, 0, "firstName", "Jimmy");

// value by containing
dm.updateValueContaining(TableNumberOne.class, "firstName", "Jimmy", "NotAlice");

// Updating by id
LinkedHashMap<Object, Object> updateData = new LinkedHashMap<>();
updateData.put("firstName", "alice#02");
updateData.put("lastName", "ecila");
updateData.put("emailName", "alice#02@fakegmail.com");
updateData.put("id", "4");

LinkedHashMap<Object, Object> updateData2 = new LinkedHashMap<>();
updateData2.put("firstName", "alice#03");
updateData2.put("lastName", "ecila");
updateData2.put("emailName", "alice#03@fakegmail.com");
updateData2.put("id", "5");

dm.updateById(TableNumberOne.class, updateData);
dm.updateById(TableNumberOne.class, updateData2);


// updating by containing (kinda equals though)
LinkedHashMap<Object, Object> newUpdateData = new LinkedHashMap<>();
updateData.put("firstName", "Nah");
updateData.put("lastName", "RatherNotProvideThis");
updateData.put("emailName", "nottoday@fakegmail.com");
updateData.put("id", "5");

dm.updateContaining(TableNumberOne.class, updateData2, newUpdateData);
```
## Deleting Data
Methods:
* ```deleteById(SemiClass table, int id)```
* ```deleteByFromIdToId(SemiClass table, int fromId, int toId)```
* ```deleteContaining(SemiClass table, Object key, Object value)```
```java
dm.deleteById(TableNumberOne.class, 10);
dm.deleteByFromIdToId(TableNumberOne.class, 6, 8);
dm.deleteContaining(TableNumberOne.class, "firstName", "Nah");
```
## Finding Data
Methods:
* ```findById(SemiClass table, int id)```
* ```findByValueContaining(SemiClass table, String key, String value)```
* ```findAllValuesOfKey(SemiClass table, String key)```
```java
LinkedHashMap<Object, Object> result = dm.findById(TableNumberOne.class, 0);
List<LinkedHashMap<Object, Object>> result2 = dm.findByValueContaining(TableNumberOne.class, "firstName", "alice#02");
List<Map.Entry<Object, Object>> result3 = dm.findAllValuesOfKey(TableNumberOne.class, "firstName");
```
## Extra's

### Getting last record
```java
// Getting last record
int lastRecordId = JAutoIncrement.get(new SemiClass(TableNumberOne.class)) - 2;
Logger.info("Last record ID: " + lastRecordId);
Logger.info("Last record contents: " + FSJJsonReader.read(lastRecordId, new SemiClass(TableNumberOne.class)));
```

# All Legacy FSJDatabase CRUD examples

Adding to a table:
```java
// Creating the data to add
LinkedHashMap<String, String> testData = new LinkedHashMap<>();
testData.put("firstName", "Alice");
testData.put("lastName", "Smith");
testData.put("email", "alice@fakegmail.com");

// Add the data
try {
// sometimes this can throw an IO exception, if it has invalid data it is VERY much likely to throw a runtime exception
data.addToTable(TableNumberOne.class, testData);

} catch (RuntimeException | IOException e) {
    throw new RuntimeException("Unimplemented try-catch block");
}
```
## All CRUD Operations Combined (From [ExampleClass](../../FSJDatabase/blob/master/src/main/java/com/snugdoug/fsjdatabase/examples/ExampleClass.java))

Near all of these can throw RuntimeExceptions, it is recommended to use a try catch for each of them even though I am not.

```java
public class ExampleClass {
    public static void main(String[] args) {
        // Configuring, MUST be before the init call so it auto-detects it.
        // Characters such as /,\, etc., aren't allowed.
        FSJDatabaseConfiguration fsjdbConfig = new FSJDatabaseConfiguration().build("FSJDB_TestingDB");

        // initialize fsjdb
        FSJDatabaseInitializer fsjdb = new FSJDatabaseInitializer(ExampleClass.class);


        // Creating data to add
        LinkedHashMap<String, String> testData = new LinkedHashMap<>();
        testData.put("firstName", "Alice");
        testData.put("lastName", "Smith");
        testData.put("email", "alice@fakegmail.com");

        // Creating FREE TABLE data
        LinkedHashMap<String, String> freeTableTestData = new LinkedHashMap<>();
        freeTableTestData.put("firstName", "Alice");
        freeTableTestData.put("lastName", "Smith");
        freeTableTestData.put("email", "alice@fakegmail.com");
        freeTableTestData.put("phone", "phone_number");
        freeTableTestData.put("phone_model", "phone_model");
        freeTableTestData.put("phone_model2", "phone_model");
        freeTableTestData.put("phone_model3", "phone_model");

        // Testing without auto increment
        LinkedHashMap<String, String> noAutoIncrementData = new LinkedHashMap<>();
        noAutoIncrementData.put("firstName", "Alice");
        noAutoIncrementData.put("lastName", "Smith");
        noAutoIncrementData.put("email", "alice@fakegmail.com");
        noAutoIncrementData.put("id", "1");

        // Deleting data
        data.deleteById(TableNumberOne.class, 5);
        data.deleteByFromIdToId(TableNumberOne.class, 10, 11);
        data.deleteContaining(TableNumberOne.class, "firstName", "AliceE");

        // Updating Data
        data.updateValueById(TableNumberOne.class, 28, "firstName", "Jonny");
        data.updateValueContaining(TableNumberOne.class, "firstName", "AliceEE", "John");

        LinkedHashMap<String, String> updatingOneData = new LinkedHashMap<>();
        updatingOneData.put("firstName", "AliceEEEEE");
        updatingOneData.put("lastName", "AliceEEEEE");
        updatingOneData.put("emailName", "AliceEEEEE");
        updatingOneData.put("id", "27");

        data.updateById(TableNumberOne.class, updatingOneData);

        LinkedHashMap<String, String> updatingTwoData = new LinkedHashMap<>();
        updatingTwoData.put("firstName", "Jimmy");
        updatingTwoData.put("lastName", "Smith");
        updatingTwoData.put("emailName", "jimmy@fakegmail.com");

        LinkedHashMap<String, String> updatingTwoSearchTerm = new LinkedHashMap<>();
        updatingTwoSearchTerm.put("firstName", "AliceEEE");
        updatingTwoSearchTerm.put("lastName", "Smith");
        updatingTwoSearchTerm.put("email", "alice@fakegmail.com");

        data.updateContaining(TableNumberOne.class, updatingTwoSearchTerm, updatingTwoData);

        // finding data
        System.out.println(data.findById(TableNumberOne.class, 28));
        System.out.println(data.findByValueContaining(TableNumberOne.class, "firstName", "Jimmy"));


        try {
            // sometimes this can throw an IO exception (never have had a case where it HAS though), if it has invalid data it is VERY much likely to through a runtime exception
            data.addToTable(TableNumberOne.class, testData);
            data.addToTable(TableNumberThree.class, freeTableTestData);
            data.addToTable(TableNumberTwo.class, noAutoIncrementData);
        } catch (RuntimeException | IOException e) {
            throw new RuntimeException(e);
        }
    }
```

# Advanced

## ParserMap/ParserHashMap (Legacy)

Creating a ParserMap and ParserHashMap are near the same, the only difference is insertion order (ParserMap) versus no order (ParserHashMap), its required when making one to give an impl of ParserConverter, this is required because the Parser class always returns Map<String, String>
```java
ParserMap parserMap = new ParserMap<key, value>(new DefaultParserConverter) {};
```
Now to use the special parserMap feature, also you can replace the ParserMap with ParserHashMap and it will be the same

```java
parserMap.put("key=val");
parserMap.replaceWithParser("key", "val", "key=newVal");

System.out.println("Parser(Hash) Map: " + parserMap)
```

Aside from that, near the rest of the map is the same as a normal map.
What if I want to create a custom ParserConverter, though?

Creating a Parser Converter is decently simple, this is the default:
```java
public class DefaultParserConverter implements ParserConverter {
    private final Map<Class, Function<String, ?>> registry = new HashMap<>();

    public DefaultParserConverter() {
        registry.put(String.class, s -> s);
        registry.put(Integer.class, Integer::parseInt);
        registry.put(Long.class, Long::parseLong);
        registry.put(Float.class, Float::parseFloat);
        registry.put(Double.class, Double::parseDouble);
        registry.put(Boolean.class, Boolean::parseBoolean);
        registry.put(Byte.class, Byte::parseByte);
        registry.put(Short.class, Short::parseShort);
    }


    /**
     * Converts a type string to another type
     *
     * @param input      the string to convert
     * @param targetType the target type to convert the input str to
     * @return           returns the modified input
     * @param <T>        This makes it so you can actually get an output
     */
    @Override
    public <T> T convert(String input, TypeToken<T> targetType) {

        Function<String, ?> func = registry.get(targetType.getRawType());

        if (func == null) {
            throw new UnsupportedOperationException("No converter registered for " + targetType.getRawType());
        }

        return (T) func.apply(input);
    }
}
```
## TableMeta
The [TableMeta](https://github.com/snugdoug/FSJDatabase/blob/master/src/main/java/com/snugdoug/fsjdatabase/data/annotation/TableMeta.java) class provides information about a table, this includes:
* tableClass (SemiClass)
* tableName (String)
* freeTable (boolean)
* autoIncrement (boolean)
* columnFields (List<SemiField>)
* columnNames (List<String>)
* idField (SemiField)
* getByColumnNames (Map<String>, SemiField>)
* getFieldAnnotationsByName (Map<String>, List<String>>)

The two main ways to use TableMeta are the **of** methods. These can be the paths to the meta file in the FSJDatabase structure, or be the class to analyze. For utility, the methods **toList** and **toMap** exist. 

> [!IMPORTANT]
>For getFieldAnnotations, it is not included in the toMap, as the structure writes the map. 
>By that, I need the getFieldAnnotations to be saved differently, so I cant put it in toMap.

## [SemiClass](https://github.com/snugdoug/FSJDatabase/blob/master/src/main/java/com/snugdoug/fsjdatabase/util/clazz/SemiClass.java) and [SemiField](https://github.com/snugdoug/FSJDatabase/blob/master/src/main/java/com/snugdoug/fsjdatabase/util/field/SemiField.java)
You may be wondering why these exist, simply, it is because of the **CLI** expansion in FSJDatabase 1.4.2.
The SemiClass behaves near like a normal class (some duplicate methods of normal class etc), except it allows FSJDatabase to create "classes" out of thin air without java saying "No."

SemiField's are near the same premise of the SemiClass, I couldn't make fields out of thin air without the class, so I made the SemiField to replace the regular field. The SemiField instead of being accurate to the normal version, is just completely different.

>[!NOTE]
>Following this, the JDataManager and legacy DataManager methods support the SemiClass as their main source of information instead of the class.<br>
>You don't have to migrate code as I override the methods to support normal classes (converting normal classes to SemiClass)

## [FSJJsonReader](https://github.com/snugdoug/FSJDatabase/blob/master/src/main/java/com/snugdoug/fsjdatabase/data/json/FSJJsonReader.java) and [FSJJsonWriter](https://github.com/snugdoug/FSJDatabase/blob/master/src/main/java/com/snugdoug/fsjdatabase/data/json/FSJJsonWriter.java)

### FSJJsonReader

The FSJJsonReader is a utility class to help read from the database.

The read method looks like this:
```java
public static LinkedHashMap<Object, Object> read(int id, SemiClass table)
```
This has the id field, and the table field, each doing their respective jobs to find the file.<br>
Then using the **Gson** library, it converts the JSON files to a LinkedHashMap<Object, Object>.
### FSJJsonWriter
The FSJJsonWriter is a utility class to help write to the database.

The write method looks like this:
```java
public static void write(LinkedHashMap map, SemiClass table, int id, boolean autoIncrement)
```
Just like the FSJJsonReader's read method, it has an id field, and a table field. Once again doing their respective jobs.<br>
Again, using the **Gson** library, it converts the LinkedHashMap to JSON then writes it.