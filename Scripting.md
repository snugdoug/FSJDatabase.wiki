# What is Scripting?

>[!IMPORTANT]
>It is highly recommended to see the basics first if you haven't!

Scripting allows for using the JDataManager in a different way.,br>
The syntax is usually something like this:
```text
SELECT TableNumberOne WHERE id EQUAL 1
```
The two main methods to create scripts are inline scripting, as well as outside scripting, each are covered in their respective areas.
See Syntax for learning how FSJS works.

>[!NOTE]
>If you are wondering, FSJS stands for File Structure Java Script.

# Syntax
>[!NOTE]
>FSJS syntax is very similar to SQL, though different.<br>


## Main syntax
In FSJS there are the main operations:<br>
* SELECT<br>
There is only one currently, after select you put your table name, example:<br>
```text
SELECT TableNumberOne
```
Then you have a few options I will list the full examples below:
```text
SELECT TableNumberOne WHERE|DELETE [field] [options]
SELECT TableNumberOne WHERE [yourIdFieldName] EQUAL|GREATER|LESS|VCONTAIN|ALLKV idNum|containing|key

SELECT TableNumberOne DELETE [yourIdFieldName] EQUAL idNum
SELECT TableNumberOne DELETE [field] VCONTAIN containing
```
## Type syntax
Type syntax allows for typing doubles and values with spaces.<br>
The syntax's are: 
* $lit[Text with space] - adapts the input to allow spaces<br> 
* $num[5] - converts a input to a number

# In-line Scripting
Inline scripting is very easy, you simply do this:
```java
JDataManager jdm = new JDataManager();
Script script = new Script("[syntax]");
List<LinkedHashMap<Integer, LinkedHashMap<Object, Object>>> result = jdm.parse(script);
```
# External Scripts
>[!WARNING]
>Be careful with external scripts, as anyone can modify them!<br>

External scripting is also very easy to use. 
You simply do these steps:<br>
1. Create a script file in the database under the script folder (db/scripts/script.fsjs)<br>
2. Run it<br>

To run it do this:
```java
JDataManager jdm = new JDataManager();
ScriptLoader loader = new ScriptLoader("scriptName");
List<LinkedHashMap<Integer, LinkedHashMap<Object, Object>>> result = jdm.parse(loader.load());

Logger.info("File loaded result: " + result);

// reusing the loader
loader.select("newScriptName");
result = jdm.parse(loader.load());
Logger.info("New file loaded result: " + result);
```