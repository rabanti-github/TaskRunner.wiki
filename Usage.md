# Execution
## Normal Usage:

<code>TaskRunner.exe -r [path to configuration] &lt;options&gt;</code>

<b>Generation of example files of the configuration:</b>

<code>TaskRunner.exe -e</code>

<b>Generation of markdown files of the documentation:</b>

<code>TaskRunner.exe -m</code>

Path to the configuration: A relative or absolute path to the configuration as XML file

# Parameter Handling
The flag <code>-p</code> or <code>--param</code> delivers a temporary parameter to the TaskRunner. The parameter is only valid during the execution of the loaded task.

Syntax: <code>-p|--param:<i>&lt;data type&gt;</i>:<i>&lt;param name&gt;</i>:<i>&lt;param value&gt;</i></code>

The parameter flag contains 3 or 4 parts, delimited by colons:
* 1: <b>Flag Identifier</b> (-p or --param)
* 2: (Optional) <b>Data Type</b>. Valid values are '<code>s</code>' for string, '<code>b</code>' for boolean and '<code>n</code>' for number (double). If this part is omitted, the value will be handled as string
* 3: <b>Parameter Name</b> (unique alphanumeric string [0-9, a-z, A-Z, _], without spaces or colons)
* 4: <b>Parameter Value</b> (The value will be parsed to boolean or double in case of the data types '<code>b</code>' or '<code>n</code>')

## Examples:
```dos
-p:n:NUMBER_OF_FILES:8

--param:b:MATCH:true

--param:NAME:machien1

-p:s:NAME:"Name with spaces"

--param:COMMENT:'Other quotes are also OK'
```


# Flags / Options
<code>-r | --run</code>:      Runs a task defined in the subsequent config file (path)

<code>-e | --example</code>:  Runs the demo command and generates example configurations in the program folder

<code>-o | --output</code>:   Enables the output mode. The results of the task will be displayed in the command shell

<code>-s | --stop</code>:     The task runner stops after an error, otherwise all sub-tasks are executed until the end of the configuration

<code>-l | --log</code>:      Enables logging. After the flag a valid path (absolute or relative) to a logfile must be defined 

<code>-h | --help</code>:     Shows the program help

<code>-d | --docs</code>:     Shows the menu with the documentation

<code>-m | --markdown</code>: Saves the documentation as markdown files 


# Possible Tasks
## DeleteFileTask:

The tasks deletes one or several files. There are no additional options. At the moment, no wildcards are allowed.

## DeleteRegKeyTask:

The task deletes a value of a reg key in the Windows registry. Several hives like HKLM or HKCU can be defined. Note that write permission to the registry mus be granted to execute such a task.

## WriteLogTask:

Writes a defined text with the time stamp of the execution time into the defined log file. The logfile header is optional and can be passed as argument (see demo files).

## StartProgramTask:

Starts one or several programs with optional arguments. It is possible to define whether the sub tasks are executed synchronous or asynchronous. The later can cause freezing of the task runner if a executed application is not terminated (process is still running).

## ControlServiceTask:

Starts, restarts, pauses, resumes or stops a Windows Servcie by its name. It is possible to define a remote machine name. Furthermore a specific tmeout period can be defined.

## KillProcessTask:

Termines one or more processes by its name. It is possible to define a remote machine name.

## MetaTask:

 A MetaTask loads the configuration files (xml) of other TaskRunner configurations and executes them
 
 
# Mixed Tasks
If the attribute <code>type</code> in the <code>&lt;task&gt;</code> tag is set to the value <b>MixedTask</b>, any of the available Tasks can be described in one configuration file. Otherwise, only one task type (as Sub-Tasks) is used in one configuration file.