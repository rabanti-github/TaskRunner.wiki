# Control Service Task

## Description

The tasks controls a Windows Service. Possible options are start, stop, restart, pause and resume. An additional remote machine name can be defined. Note that administrative permissions may be necessary to execute such a task.



## Tags

The following specific tags are defined (see also demo files)

***


Value | Description
--- | ---
&lt;task&gt; | The &lt;task&gt; tag is the root tag of the Task.
&lt;items&gt; | The &lt;items&gt; tag is the container tag for all Sub-Tasks.
&lt;description&gt; [1] | The outer &lt;description&gt; tag is an informal tag for the description of the task
&lt;arguments&gt; | The &lt;arguments&gt; tag is the container tag for all arguments within the &lt;controlServiceItem&gt; tag.
&lt;description&gt; [2] | The inner &lt;description&gt; tag is an informal tag for the description of the Sub-Task 
&lt;controlServiceItem&gt; | Main tag of a Sub-Task within the &lt;items&gt; tag
&lt;mainValue&gt; | Defines the name of the service
&lt;argument&gt; | The optional &lt;argument&gt; tag within the &lt;arguments&gt; tag contains the name of the remote machine if applicable


## Attributes

The following attributes are defined

***


Value | Description
--- | ---
name [1] | The first name attribute is a informal identifier for the Task. It is part of the &lt;task&gt; tag (root tag) and mandatory.
type | The type attribute is a the identifier for the Task type. It is part of the &lt;task&gt; tag (root tag) and mandatory. For this Task-Type the valid value is 'ControlService'.
name [2] | The second name attribute is a informal identifier for the Sub-Task. It is part of the &lt;controlServiceItem&gt; tag and mandatory. 
action | Indicates the action of the task. Valid values are 'start', 'stop', 'restart', 'pause' and 'resume'. The attribute is part of the &lt;controlServiceItem&gt; tag.
waitForStatus | Indicates whether TaskRunner waits until the final status of the action is reached. Valid values are 'true' and 'false'. The attribute is part of the &lt;controlServiceItem&gt; tag.
timeout | Indicates the number of seconds to wait until abort of the attempt. Valid values are 0 and positive integers. The attribute is part of the &lt;controlServiceItem&gt; tag.


## Status Codes

The Status Code (byte 4 of the Execution Code) is part of the whole Execution Code. The Execution Code consists of:

***


Value | Description
--- | ---
[byte 1] | Execution Mode
[byte 2] | Task Type
[byte 3] | Status of the Execution
[byte 4] | Status Code

Following Status Codes are defined for the Status (byte 3 of the Execution Code) '01' [Success] and '02' [Error] for this Task Type '05'.

Value | Description
--- | ---
xx&#124;05&#124;01&#124;01 | The service was stopped successfully
xx&#124;05&#124;01&#124;02 | The service was started successfully
xx&#124;05&#124;01&#124;03 | The service was restarted successfully
xx&#124;05&#124;01&#124;04 | The service was paused successfully
xx&#124;05&#124;01&#124;05 | The service was resumed successfully
xx&#124;05&#124;02&#124;01 | The action could not be performed on the service due to an unknown reason
xx&#124;05&#124;02&#124;02 | No service to control was defined
xx&#124;05&#124;02&#124;03 | No action to control a service was defined
xx&#124;05&#124;02&#124;04 | An undefined control action was defined
xx&#124;05&#124;02&#124;05 | No timeout value was defined
xx&#124;05&#124;02&#124;06 | The timeout value is invalid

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
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" enabled="true" type="ControlService" name="Demo-Task">
  <items>
    <controlServiceItem enabled="true" name="Control-Service-Task_1" action="stop" waitForStatus="true" timeout="10">
      <mainValue>WindowsService_1</mainValue>
      <description>This is sub-task 1</description>
      <arguments />
    </controlServiceItem>
    <controlServiceItem enabled="true" name="Control-Service-Task_2" action="stop" waitForStatus="false" timeout="10">
      <mainValue>WindowsService_2</mainValue>
      <description>This is sub-task 2</description>
      <arguments>
        <argument>remote_machine_name</argument>
      </arguments>
    </controlServiceItem>
    <controlServiceItem enabled="true" name="Control-Service-Task_3" action="stop" waitForStatus="false" timeout="10">
      <mainValue>WindowsService_3</mainValue>
      <description>This is sub-task 3</description>
      <arguments>
        <argument>remote_machine_name</argument>
      </arguments>
    </controlServiceItem>
  </items>
  <description>This is a demo Task with several sub-tasks of the type ControlService</description>
</task>
```