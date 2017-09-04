# Delete File Task

## Description

The tasks deletes one or several files. There are no additional options. At the moment, no wildcards are allowed.



## Tags

The following specific tags are defined (see also the demo files or the example configuration)

***


Value | Description
--- | ---
&lt;task&gt; | The &lt;task&gt; tag is the root tag of the Task.
&lt;items&gt; | The &lt;items&gt; tag is the container tag for all Sub-Tasks.
&lt;description&gt; [1] | The outer &lt;description&gt; tag is an informal tag for the description of the task
&lt;arguments&gt; | The &lt;arguments&gt; tag is the container tag for all arguments within the &lt;deleteFileItem&gt; tag.
&lt;description&gt; [2] | The inner &lt;description&gt; tag is an informal tag for the description of the Sub-Task 
&lt;deleteFileItem&gt; | Main tag of a Sub-Task within the &lt;items&gt; tag
&lt;mainValue&gt; | Defines the full path to the file to delete


## Attributes

The following attributes are defined

***


Value | Description
--- | ---
name [1] | The first name attribute is a informal identifier for the Task. It is part of the &lt;task&gt; tag (root tag) and mandatory.
type | The type attribute is a the identifier for the Task type. It is part of the &lt;task&gt; tag (root tag) and mandatory. For this Task-Type the valid value is 'DeleteFile'.
name [2] | The second name attribute is a informal identifier for the Sub-Task. It is part of the &lt;deleteFileItem&gt; tag and mandatory. 
useParam | The useParam attribute indicates whether a global parameter is used instead of the main value of the config file. In this case, the &lt;mainValue&gt; tag contains the parameter name and not the actual value. It is part of the &lt;deleteFileItem&gt; tag and mandatory. Valid values are 'true' and 'false' (default).


## Status Codes

The Status Code (byte 4 of the Execution Code) is part of the whole Execution Code. The Execution Code consists of:

***


Value | Description
--- | ---
[byte 1] | Execution Mode
[byte 2] | Task Type
[byte 3] | Status of the Execution
[byte 4] | Status Code

Following Status Codes are defined for the Status (byte 3 of the Execution Code) '01' [Success] and '02' [Error] for this Task Type '01'.

Value | Description
--- | ---
xx&#124;01&#124;01&#124;01 | The file was deleted successfully
xx&#124;01&#124;01&#124;02 | The file does not exist. Nothing to do
xx&#124;01&#124;02&#124;01 | The file could not be deleted due to an unknown reason
xx&#124;01&#124;02&#124;02 | No file to delete was defined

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
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" enabled="true" type="DeleteFile" name="Demo-Task">
  <items>
    <deleteFileItem enabled="true" useParam="false" name="Delete-File-Task_1">
      <mainValue>C:\temp\filesToDelete\file1.txt</mainValue>
      <description>This is sub-task 1</description>
    </deleteFileItem>
    <deleteFileItem enabled="true" useParam="false" name="Delete-File-Task_2">
      <mainValue>C:\temp\filesToDelete\file2.txt</mainValue>
      <description>This is sub-task 2</description>
    </deleteFileItem>
    <deleteFileItem enabled="true" useParam="true" name="Delete-File-Task_3">
      <mainValue>PARAM_NAME_1</mainValue>
      <description>This is sub-task 3. This Sub-Tasks uses a value of a global Parameter (passed as flag -p|--param) with the parameter name PARAM_NAME_1</description>
    </deleteFileItem>
  </items>
  <description>This is a demo Task with several sub-tasks of the type DeleteFile</description>
</task>
```