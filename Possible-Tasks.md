# DeleteFileTask

The tasks deletes one or several files. There are no additional options. At the moment, no wildcards are allowed.

## Example configuration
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

# DeleteRegKeyTask

The task deletes a value of a reg key in the Windows registry. Several hives like HKLM or HKCU can be defined. Note that write permission to the registry mus be granted to execute such a task.

## Example configuration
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

# WriteLogTask

Writes a defined text with the time stamp of the execution time into the defined log file. The logfile header is optional and can be passed as argument.

## Example configuration
```xml
<?xml version="1.0" encoding="utf-8"?>
<task xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" type="WriteLog" name="Demo-Task">
  <items>
    <writeLogItem name="Write-Log-Task_1">
      <mainValue>C:\temp\logs\logfile.log</mainValue>
      <description>This is sub-task 1</description>
      <arguments>
        <argument>Text to write (separate fields using tab) no. 1</argument>
        <argument>Date	HeaderValue1	HeaderValue2
*********************************************</argument>
      </arguments>
    </writeLogItem>
    <writeLogItem name="Write-Log-Task_2">
      <mainValue>C:\temp\logs\logfile.log</mainValue>
      <description>This is sub-task 2</description>
      <arguments>
        <argument>Text to write (separate fields using tab) no. 2</argument>
        <argument>Date	HeaderValue1	HeaderValue2
*********************************************</argument>
      </arguments>
    </writeLogItem>
    <writeLogItem name="Write-Log-Task_3">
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

# StartProgramTask

Starts one or several programs with optional arguments. It is possible to define whether the sub tasks are executed synchronous or asynchronous. The later can cause freezing of the task runner if a executed application is not ended.

## Example configuration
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