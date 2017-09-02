# Start Program Task

## Description

Starts one or several programs with optional arguments. It is possible to define whether the sub tasks are executed synchronous or asynchronous. The later can cause freezing of the task runner if an executed application is not terminated (process still running).



## Tags

The following specific tags are defined (see also demo files)

***


Value | Description
--- | ---
&lt;task&gt; | The &lt;task&gt; tag is the root tag of the Task.
&lt;items&gt; | The &lt;items&gt; tag is the container tag for all Sub-Tasks.
&lt;description&gt; [1] | The outer &lt;description&gt; tag is an informal tag for the description of the task
&lt;arguments&gt; | The &lt;arguments&gt; tag is the container tag for all arguments within the &lt;startProgramItem&gt; tag.
&lt;description&gt; [2] | The inner &lt;description&gt; tag is an informal tag for the description of the Sub-Task 
&lt;startProgramItem&gt; | Main tag of a Sub-Task within the &lt;items&gt; tag.
&lt;mainValue&gt; | Defines full path to the program to start.
&lt;argument&gt; | Each &lt;argument&gt; tag within the &lt;arguments&gt; tag contains one (optional) program argument


## Attributes

The following attributes are defined

***


Value | Description
--- | ---
name [1] | The first name attribute is a informal identifier for the Task. It is part of the &lt;task&gt; tag (root tag) and mandatory.
type | The type attribute is a the identifier for the Task type. It is part of the &lt;task&gt; tag (root tag) and mandatory. For this Task-Type the valid value is 'StartProgram'.
name [2] | The second name attribute is a informal identifier for the Sub-Task. It is part of the &lt;startProgramItem&gt; tag and mandatory. 
runAsynchronous | Indicates whether the Sub-Tasks are executed synchronous (all programs are started at the same time) or asynchronous (programs are started sequentially). Valid values are 'true' and 'false'. The attribute is part of the &lt;startProgramItem&gt; tag.


## Status Codes

The Status Code (byte 4 of the Execution Code) is part of the whole Execution Code. The Execution Code consists of:

***


Value | Description
--- | ---
[byte 1] | Execution Mode
[byte 2] | Task Type
[byte 3] | Status of the Execution
[byte 4] | Status Code

Following Status Codes are defined for the Status (byte 3 of the Execution Code) '01' [Success] and '02' [Error] for this Task Type '03'.

Value | Description
--- | ---
xx&#124;03&#124;01&#124;01 | Program was started successfully asynchronous
xx&#124;03&#124;01&#124;02 | Program was started successfully synchronous
xx&#124;03&#124;02&#124;01 | The program could not be executed due to an unknown reason
xx&#124;03&#124;02&#124;02 | An error occurred during the asynchronous execution
xx&#124;03&#124;02&#124;03 | No program to execute was defined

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
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" enabled="true" type="StartProgram" name="Demo-Task">
  <items>
    <startProgramItem enabled="true" name="Start-Program-Task_1" runAsynchronous="true">
      <mainValue>C:\temp\apps\app1.exe</mainValue>
      <description>This is sub-task 1</description>
      <arguments>
        <argument>ARG1</argument>
        <argument>ARG2</argument>
      </arguments>
    </startProgramItem>
    <startProgramItem enabled="true" name="Start-Program-Task_2" runAsynchronous="true">
      <mainValue>C:\temp\apps\app2.exe</mainValue>
      <description>This is sub-task 2</description>
      <arguments>
        <argument>ARG1</argument>
        <argument>ARG2</argument>
      </arguments>
    </startProgramItem>
    <startProgramItem enabled="true" name="Start-Program-Task_3" runAsynchronous="true">
      <mainValue>C:\temp\apps\app3.exe</mainValue>
      <description>This is sub-task 3</description>
      <arguments>
        <argument>ARG1</argument>
        <argument>ARG2</argument>
      </arguments>
    </startProgramItem>
  </items>
  <description>This is a demo Task with several sub-tasks of the type StartProgram</description>
</task>
```