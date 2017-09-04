# Kill Process Task

## Description

The tasks terminates one or more Windows processes by the process(es) name(s). An additional remote machine name can be defined. Note that administrative permissions may be necessary to execute such a task.



## Tags

The following specific tags are defined (see also the demo files or the example configuration)

***


Value | Description
--- | ---
&lt;task&gt; | The &lt;task&gt; tag is the root tag of the Task.
&lt;items&gt; | The &lt;items&gt; tag is the container tag for all Sub-Tasks.
&lt;description&gt; [1] | The outer &lt;description&gt; tag is an informal tag for the description of the task
&lt;arguments&gt; | The &lt;arguments&gt; tag is the container tag for all arguments within the &lt;killProcessItem&gt; tag.
&lt;description&gt; [2] | The inner &lt;description&gt; tag is an informal tag for the description of the Sub-Task 
&lt;killProcessItem&gt; | Main tag of a Sub-Task within the &lt;items&gt; tag
&lt;mainValue&gt; | Defines the name of the process
&lt;argument&gt; | The optional &lt;argument&gt; tag within the &lt;arguments&gt; tag contains the name of the remote machine if applicable. If the argumentIsParamName attribute is set to true, each argument is a global parameter name instead of the actual value. In this case, the value will be resolved at runtime


## Attributes

The following attributes are defined

***


Value | Description
--- | ---
name [1] | The first name attribute is a informal identifier for the Task. It is part of the &lt;task&gt; tag (root tag) and mandatory.
type | The type attribute is a the identifier for the Task type. It is part of the &lt;task&gt; tag (root tag) and mandatory. For this Task-Type the valid value is 'KillProcess'.
name [2] | The second name attribute is a informal identifier for the Sub-Task. It is part of the &lt;killProcessItem&gt; tag and mandatory. 
useParam | The useParam attribute indicates whether a global parameter is used instead of the main value of the config file. In this case, the &lt;mainValue&gt; tag contains the parameter name and not the actual value. It is part of the &lt;killProcessItem&gt; tag and mandatory. Valid values are 'true' and 'false' (default).
argumentIsParamName | Indicates whether the arguments are the parameter names (of global parameters) and not the actual values. Valid values of the parameter are 'true' and 'false'. The attribute is part of the &lt;killProcessItem&gt; tag and is optional.


## Status Codes

The Status Code (byte 4 of the Execution Code) is part of the whole Execution Code. The Execution Code consists of:

***


Value | Description
--- | ---
[byte 1] | Execution Mode
[byte 2] | Task Type
[byte 3] | Status of the Execution
[byte 4] | Status Code

Following Status Codes are defined for the Status (byte 3 of the Execution Code) '01' [Success] and '02' [Error] for this Task Type '06'.

Value | Description
--- | ---
xx&#124;06&#124;01&#124;01 | The process was terminated successfully
xx&#124;06&#124;01&#124;02 | The process does not exist. Nothing to do
xx&#124;06&#124;02&#124;01 | The process could not be terminated due to an unknown reason
xx&#124;06&#124;02&#124;02 | No process to terminate was defined
xx&#124;06&#124;02&#124;03 | The parameter is not defined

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
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" enabled="true" type="KillProcess" name="Demo-Task">
  <items>
    <killProcessItem enabled="true" useParam="false" name="Kill-Process-Task_1" argumentIsParamName="false">
      <mainValue>notepad</mainValue>
      <description>This is sub-task1</description>
    </killProcessItem>
    <killProcessItem enabled="true" useParam="false" name="Kill-Process-Task_2" argumentIsParamName="false">
      <mainValue>notepad</mainValue>
      <description>This is sub-task2</description>
      <arguments>
        <argument>remote_machine_name</argument>
      </arguments>
    </killProcessItem>
    <killProcessItem enabled="true" useParam="true" name="Kill-Process-Task_3" argumentIsParamName="true">
      <mainValue>PARAM_NAME_1</mainValue>
      <description>This is sub-task3. The argument is the name of a global parameter and not the actual value of the remote machine name. This Sub-Tasks uses a value of a global Parameter (passed as flag -p|--param) with the parameter name PARAM_NAME_1</description>
      <arguments>
        <argument>PARAM_NAME_2</argument>
      </arguments>
    </killProcessItem>
  </items>
  <description>This is a demo Task with several sub-tasks of the type KillProcess</description>
</task>
```