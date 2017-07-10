# General information about the configuration
The configuration of the task types is defined as XML files. These files are deserialized by the TaskRunner. Therefore, it is essential that you do not alter the tag names or the structure of the files. Only modify the values, add or remove elements.
The main tag is the <code>&lt;task&gt;</code> tag. The attribute <code>type</code> defines the type of the task. Valid values are:
* `DeleteFile`
* `DeleteRegKey`
* `StartProgram`
* `WriteLog`

The <code>name</code> attribute is an informal name of the task. The value can be defined freely. The tag <code>&lt;description&gt;</code> is an informal description of the task. The content is only meant as documentation of the task.
The <code>&lt;items&gt;</code> tag contains all sub tasks. See the documentation of the particular task types for further information.

# Task Types
The following task types are defined so far

## DeleteFileTask

The task deletes one or several files. There are no additional options. At the moment, no wildcards are allowed.

### Elements of configuration

The main tag (element in the <code>&lt;items&gt;</code> tag) of the this task type is <code>&lt;deleteFileItem&gt;</code>.

The <code>name</code> attribute is an informal name of the sub task. The value can be defined freely.

The tag <code>&lt;mainValue&gt;</code> contains the file to delete (absolute or relative path). Please keep in mind that relative paths can cause problems if TaskRunner is executed by another application like the Windows scheduler. 

The tag <code>&lt;description&gt;</code> is an informal description of  the sub task.

The tag <code>&lt;arguments&gt;</code> remains empty because there are no arguments regarding file deletion so far.


### Example configuration
```xml
<?xml version="1.0" encoding="utf-8"?>
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" type="DeleteFile" name="Demo-Task">
  <items>
    <deleteFileItem name="Delete-File-Task_1">
      <mainValue>C:\temp\filesToDelete\file1.txt</mainValue>
      <description>This is sub-task 1</description>
      <arguments />
    </deleteFileItem>
    <deleteFileItem name="Delete-File-Task_2">
      <mainValue>C:\temp\filesToDelete\file2.txt</mainValue>
      <description>This is sub-task 2</description>
      <arguments />
    </deleteFileItem>
    <deleteFileItem name="Delete-File-Task_3">
      <mainValue>C:\temp\filesToDelete\file3.txt</mainValue>
      <description>This is sub-task 3</description>
      <arguments />
    </deleteFileItem>
  </items>
  <description>This is a demo Task with several sub-tasks of the type DeleteFile</description>
</task>
```

## DeleteRegKeyTask

The task deletes a value of a key in the Windows registry. Several hives like HKLM or HKCU can be defined. Note that write permission to the registry must be granted to execute such a task.

### Elements of configuration

The main tag (element in the <code>&lt;items&gt;</code> tag) of the this task type is <code>&lt;deleteRegKeyItem&gt;</code>.

The <code>name</code> attribute is an informal name of the sub task. The value can be defined freely.

The tag <code>&lt;mainValue&gt;</code> contains the registry key without the hive, where a value has to be deleted

The tag <code>&lt;description&gt;</code> is an informal description of  the sub task.

The tag <code>&lt;arguments&gt;</code> contains two entries (order is important):
1. Registry hive of the defined registry key. Valid entries are:
* `HKLM` (Local Machine)
* `HKCU` (Current User)
* `HKCR` (Classes Root)
* `HKCC` (Current Config)
* `HKPD` (Performance Data)
* `HKU` (Users)
2. The name of the registry value to delete (in the key)


### Example configuration
```xml
<?xml version="1.0" encoding="utf-8"?>
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" type="DeleteRegKey" name="Demo-Task">
  <items>
    <deleteRegKeyItem name="Delete-Registry-Task_1">
      <mainValue>Software\Microsoft\Windows\CurrentVersion\Run\base_key</mainValue>
      <description>This is sub-task 1</description>
      <arguments>
        <argument>HKLM</argument>
        <argument>value_to_delete_1</argument>
      </arguments>
    </deleteRegKeyItem>
    <deleteRegKeyItem name="Delete-Registry-Task_2">
      <mainValue>Software\Microsoft\Windows\CurrentVersion\Run\base_key</mainValue>
      <description>This is sub-task 2</description>
      <arguments>
        <argument>HKLM</argument>
        <argument>value_to_delete_2</argument>
      </arguments>
    </deleteRegKeyItem>
    <deleteRegKeyItem name="Delete-Registry-Task_3">
      <mainValue>Software\Microsoft\Windows\CurrentVersion\Run\base_key</mainValue>
      <description>This is sub-task 3</description>
      <arguments>
        <argument>HKLM</argument>
        <argument>value_to_delete_3</argument>
      </arguments>
    </deleteRegKeyItem>
  </items>
  <description>This is a demo Task with several sub-tasks of the type DeleteRegKey</description>
</task>
```

## WriteLogTask

Writes a defined text with the time stamp of the execution time into the defined log file. The logfile header is optional and can be passed as argument.

### Elements of configuration

The main tag (element in the <code>&lt;items&gt;</code> tag) of the this task type is <code>&lt;writeLogItem&gt;</code>.

The tag contains an additional / optional <code>createFolders</code> attribute. Valid values are:
* `true` (TaskRunner will additionally create the folder structure to the logfile, if not existing)
* `false` (TaskRunner will only try to create a non-existing logfile)
* <i>none</i> (If the attribute is missing, the same behavior like `false` applies)

The <code>name</code> attribute is an informal name of the sub task. The value can be defined freely.

The tag <code>&lt;mainValue&gt;</code> contains the logfile where a value must be appended.

The tag <code>&lt;description&gt;</code> is an informal description of  the sub task.

The tag <code>&lt;arguments&gt;</code> contains two entries as <code>&lt;argument&gt;</code> tags (order is important):
1. Text to write. Use tab if several vales are intended. The first value is the time stamp (execution time) and automatically generated by the TaskRunner
2. The header row. If the log file does not exist, TaskRunner adds the file and writes this value as the fisrt line. This parameter is optional. TaskRunner will add a simple header if empty or not existing.


### Example configuration
```xml
<?xml version="1.0" encoding="utf-8"?>
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" type="WriteLog" name="Demo-Task">
  <items>
    <writeLogItem name="Write-Log-Task_1" createFolders="true">
      <mainValue>C:\temp\logs\logfile.log</mainValue>
      <description>This is sub-task 1</description>
      <arguments>
        <argument>Text to write (separate fields using tab) no. 1</argument>
        <argument>Date	HeaderValue1	HeaderValue2
*********************************************</argument>
      </arguments>
    </writeLogItem>
    <writeLogItem name="Write-Log-Task_2" createFolders="true">
      <mainValue>C:\temp\logs\logfile.log</mainValue>
      <description>This is sub-task 2</description>
      <arguments>
        <argument>Text to write (separate fields using tab) no. 2</argument>
        <argument>Date	HeaderValue1	HeaderValue2
*********************************************</argument>
      </arguments>
    </writeLogItem>
    <writeLogItem name="Write-Log-Task_3" createFolders="true">
      <mainValue>C:\temp\logs\logfile.log</mainValue>
      <description>This is sub-task 3</description>
      <arguments>
        <argument>Text to write (separate fields using tab) no. 3</argument>
        <argument>Date	HeaderValue1	HeaderValue2
*********************************************</argument>
      </arguments>
    </writeLogItem>
  </items>
  <description>This is a demo Task with several sub-tasks of the type WriteLog</description>
</task>
```

## StartProgramTask

Starts one or several programs with optional arguments. It is possible to define whether the sub tasks are executed synchronous or asynchronous. The later can cause freezing of the task runner if an executed application is not terminated (process is still running).

### Elements of configuration

The main tag (element in the <code>&lt;items&gt;</code> tag) of the this task type is <code>&lt;startProgramItem&gt;</code>.

The tag contains an additional <code>runAsynchronous</code> attribute. Valid values are:
* `true` (TaskRunner will wait with the next sub task until the executed application is terminated)
* `false` (TaskRunner will start all sub tasks parallel)

The <code>name</code> attribute is an informal name of the sub task. The value can be defined freely.

The tag <code>&lt;mainValue&gt;</code> contains the application to start.

The tag <code>&lt;description&gt;</code> is an informal description of  the sub task.

The tag <code>&lt;arguments&gt;</code> is optional and contains arguments of the application execution. Place each argument in a <code>&lt;argument&gt;</code> tag. If the argument contains spaces, enclose the argument in quotes (like command line)


### Example configuration
```xml
<?xml version="1.0" encoding="utf-8"?>
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" type="StartProgram" name="Demo-Task">
  <items>
    <startProgramItem name="Start-Program-Task_1" runAsynchronous="true">
      <mainValue>C:\temp\apps\app1.exe</mainValue>
      <description>This is sub-task 1</description>
      <arguments>
        <argument>ARG1</argument>
        <argument>ARG2</argument>
      </arguments>
    </startProgramItem>
    <startProgramItem name="Start-Program-Task_2" runAsynchronous="true">
      <mainValue>C:\temp\apps\app2.exe</mainValue>
      <description>This is sub-task 2</description>
      <arguments>
        <argument>ARG1</argument>
        <argument>ARG2</argument>
      </arguments>
    </startProgramItem>
    <startProgramItem name="Start-Program-Task_3" runAsynchronous="true">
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