# Write Log Task

## Description

Writes a defined text with the time stamp of the execution time into the defined log file. The logfile header is optional and can be passed as argument (see demo files).



## Tags

The following specific tags are defined (see also demo files)

***


Value | Description
--- | ---
&lt;task&gt; | The &lt;task&gt; tag is the root tag of the Task.
&lt;items&gt; | The &lt;items&gt; tag is the container tag for all Sub-Tasks.
&lt;description&gt; [1] | The outer &lt;description&gt; tag is an informal tag for the description of the task
&lt;arguments&gt; | The &lt;arguments&gt; tag is the container tag for all arguments within the &lt;writeLogItem&gt; tag.
&lt;description&gt; [2] | The inner &lt;description&gt; tag is an informal tag for the description of the Sub-Task 
&lt;writeLogItem&gt; | Main tag of a Sub-Task within the &lt;items&gt; tag.
&lt;mainValue&gt; | Defines filename and path of the logfile.
&lt;header&gt; | Tag to describe a header of a logfile. The particular fields are divided by tabs (\t).
&lt;argument&gt; | Each &lt;argument&gt; tag within the &lt;arguments&gt; tag contains one filed of the log entry. No tabs are required.


## Attributes

The following attributes are defined

***


Value | Description
--- | ---
name [1] | The first name attribute is a informal identifier for the Task. It is part of the &lt;task&gt; tag (root tag) and mandatory.
type | The type attribute is a the identifier for the Task type. It is part of the &lt;task&gt; tag (root tag) and mandatory. For this Task-Type the valid value is 'WriteLog'.
name [2] | The second name attribute is a informal identifier for the Sub-Task. It is part of the &lt;writeLogItem&gt; tag and mandatory. 
createFolders | Indicates whether a missing folder structure will be created when writing a log entry to a new file. Valid values are 'true' and 'false'. The attribute is part of the &lt;writeLogItem&gt; tag and is optional.


## Status Codes

The Status Code (byte 4 of the Execution Code) is part of the whole Execution Code. The Execution Code consists of:

***


Value | Description
--- | ---
[byte 1] | Execution Mode
[byte 2] | Task Type
[byte 3] | Status of the Execution
[byte 4] | Status Code

Following Status Codes are defined for the Status (byte 3 of the Execution Code) '01' [Success] and '02' [Error] for this Task Type '04'.

Value | Description
--- | ---
xx&#124;04&#124;01&#124;01 | Logfile entry was written
xx&#124;04&#124;02&#124;01 | The logfile entry could not be written due to an unknown reason
xx&#124;04&#124;02&#124;02 | Logfile could not be created or opened
xx&#124;04&#124;02&#124;03 | The directory of the logfile could not be created
xx&#124;04&#124;02&#124;04 | No logfile was defined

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
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" enabled="true" type="WriteLog" name="Demo-Task">
  <items>
    <writeLogItem enabled="true" name="Write-Log-Task_1" createFolders="true">
      <mainValue>C:\temp\logs\logfile.log</mainValue>
      <description>This is sub-task 1</description>
      <arguments>
        <argument>Text token to write 1</argument>
        <argument>Text token to write 2</argument>
        <argument>Text token to write 3</argument>
      </arguments>
      <header>Date	HeaderValue1	HeaderValue2
*********************************************</header>
    </writeLogItem>
    <writeLogItem enabled="true" name="Write-Log-Task_2" createFolders="true">
      <mainValue>C:\temp\logs\logfile.log</mainValue>
      <description>This is sub-task 2</description>
      <arguments>
        <argument>Text token to write 1</argument>
        <argument>Text token to write 2</argument>
        <argument>Text token to write 3</argument>
      </arguments>
      <header>Date	HeaderValue1	HeaderValue2
*********************************************</header>
    </writeLogItem>
    <writeLogItem enabled="true" name="Write-Log-Task_3" createFolders="true">
      <mainValue>C:\temp\logs\logfile.log</mainValue>
      <description>This is sub-task 3</description>
      <arguments>
        <argument>Text token to write 1</argument>
        <argument>Text token to write 2</argument>
        <argument>Text token to write 3</argument>
      </arguments>
      <header>Date	HeaderValue1	HeaderValue2
*********************************************</header>
    </writeLogItem>
  </items>
  <description>This is a demo Task with several sub-tasks of the type WriteLog</description>
</task>
```