# Delete Registry-Key (Value) Task

## Description

The task deletes a value of a registry key in the Windows registry. Several hives like HKLM or HKCU can be defined. Note that write permission to the registry must be granted to execute such a task.



## Tags

The following specific tags are defined (see also demo files)

***


Value | Description
--- | ---
&lt;task&gt; | The &lt;task&gt; tag is the root tag of the Task.
&lt;items&gt; | The &lt;items&gt; tag is the container tag for all Sub-Tasks.
&lt;description&gt; [1] | The outer &lt;description&gt; tag is an informal tag for the description of the task
&lt;arguments&gt; | The &lt;arguments&gt; tag is the container tag for all arguments within the &lt;deleteRegKeyItem&gt; tag.
&lt;description&gt; [2] | The inner &lt;description&gt; tag is an informal tag for the description of the Sub-Task 
&lt;deleteRegKeyItem&gt; | Main tag of a Sub-Task within the &lt;items&gt; tag
&lt;mainValue&gt; | Defines the path to the registry key without the hive
&lt;argument&gt; | Each &lt;argument&gt; tag within the &lt;arguments&gt; tag contains one value to delete within the key


## Attributes

The following attributes are defined

***


Value | Description
--- | ---
name [1] | The first name attribute is a informal identifier for the Task. It is part of the &lt;task&gt; tag (root tag) and mandatory.
type | The type attribute is a the identifier for the Task type. It is part of the &lt;task&gt; tag (root tag) and mandatory. For this Task-Type the valid value is 'DeleteRegKey'.
name [2] | The second name attribute is a informal identifier for the Sub-Task. It is part of the &lt;deleteRegKeyItem&gt; tag and mandatory. 
hive | Indicates which registry hive is accessed. Valid values are 'HKLM', 'HKCU', 'HKCR', 'HKCC', 'HKU' and 'HKPD'. The attribute is part of the &lt;deleteRegKeyItem&gt; tag.


## Status Codes

The Status Code (byte 4 of the Execution Code) is part of the whole Execution Code. The Execution Code consists of:

***


Value | Description
--- | ---
[byte 1] | Execution Mode
[byte 2] | Task Type
[byte 3] | Status of the Execution
[byte 4] | Status Code

Following Status Codes are defined for the Status (byte 3 of the Execution Code) '01' [Success] and '02' [Error] for this Task Type '02'.

Value | Description
--- | ---
xx&#124;02&#124;01&#124;01 | The value was deleted successfully
xx&#124;02&#124;01&#124;02 | The key is not existing. Nothing to do
xx&#124;02&#124;01&#124;03 | The value was not found in the key. Nothing to do
xx&#124;02&#124;02&#124;01 | The value could not be deleted due to an unknown reason
xx&#124;02&#124;02&#124;02 | The hive was not defined
xx&#124;02&#124;02&#124;03 | No value to delete was defined
xx&#124;02&#124;02&#124;04 | The hive is not defined / unknown
xx&#124;02&#124;02&#124;05 | No key to check was defined

The Execution Mode (byte 1 of the Execution Code, above indicated as xx) is the type of the task execution. The following modes are defined:


Value | Description
--- | ---
01 | No console output, no logging and no halt on errors
02 | No console output, no logging and halt on errors
03 | No console output, logging and no halt on errors
04 | No console output, logging and halt on errors
05 | Console Output, no logging and no halt on errors
06 | Console output, no logging and halt on errors
07 | Console output, logging and no halt on errors
08 | Console output, logging and halt on errors


## Example configuration

```xml
<?xml version="1.0" encoding="utf-8"?>
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" enabled="true" type="DeleteRegKey" name="Demo-Task">
  <items>
    <deleteRegKeyItem enabled="true" name="Delete-Registry-Task_1" hive="HKLM">
      <mainValue>Software\Microsoft\Windows\CurrentVersion\Run\base_key1</mainValue>
      <description>This is sub-task 1</description>
      <arguments>
        <argument>value_to_delete_1</argument>
        <argument>value_to_delete_2</argument>
        <argument>value_to_delete_3</argument>
      </arguments>
    </deleteRegKeyItem>
    <deleteRegKeyItem enabled="true" name="Delete-Registry-Task_2" hive="HKLM">
      <mainValue>Software\Microsoft\Windows\CurrentVersion\Run\base_key2</mainValue>
      <description>This is sub-task 2</description>
      <arguments>
        <argument>value_to_delete_1</argument>
        <argument>value_to_delete_2</argument>
        <argument>value_to_delete_3</argument>
      </arguments>
    </deleteRegKeyItem>
    <deleteRegKeyItem enabled="true" name="Delete-Registry-Task_3" hive="HKLM">
      <mainValue>Software\Microsoft\Windows\CurrentVersion\Run\base_key3</mainValue>
      <description>This is sub-task 3</description>
      <arguments>
        <argument>value_to_delete_1</argument>
        <argument>value_to_delete_2</argument>
        <argument>value_to_delete_3</argument>
      </arguments>
    </deleteRegKeyItem>
  </items>
  <description>This is a demo Task with several sub-tasks of the type DeleteRegKey</description>
</task>
```