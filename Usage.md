# Execution
## Normal Usage

<code>TaskRunner.exe -r [path to configuration] &lt;options&gt;</code>

Path to the configuration: A relative or absolute path to the configuration as XML file
The options are describe below. The order of the options does not matter. However, the flags <code>-r | -run</code> and <code>-l | --log</code> require a subsequent path as argument.

## Generation of example files of the configuration
<code>TaskRunner.exe -d</code>

No further options are necessary


# Flags / Options
<code>-r | --run</code>:    Runs a task defined in the subsequent config file (path)

<code>-d | --demo</code>:   Runs the demo command and generates example configurations in the program folder

<code>-o | --output</code>: Enables the output mode. The results of the task will be displayed in the command shell

<code>-s | --halt</code>:   The task runner stops after an error, othewise all sub-tasks are executed until the end of the configuration

<code>-l | --log</code>:    Enables logging. After the flag, a valid path (absolute or relative) to a logfile must be defined. TaskRunner will create a new file if the file does not exist.

<code>-h | --help</code>:    Shows the program help