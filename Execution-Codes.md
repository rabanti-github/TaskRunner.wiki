The execution code of a sub task reveals more information about the execution than just the status code (true / false).

* All codes from **1 to 999** are **successfull** execution results.
* All codes form **1000 to 1999** are unsuccessful execution results (**errors**)

# Codes
## Reserved
| Code | Description |
| ---- |:-----------|
| -1 | Sub task execution was not started (this should never happen)
| 0 | Reserved |

## DeleteFileTask
| Code | Status | Description |
| ---- |:------ |:-----------|
| 1| Success | The file does not exist. Nothing to do |
| 2 | Success | The file was deleted |
| 1000 | Error | The file could not be deleted due to an unknown reason |

## DeleteRegKeyTask
| Code | Status | Description |
| ---- |:------ |:-----------|
| 1| Success | The key / value does not exist. Nothing to do |
| 2 | Success | The value of the registry key was deleted |
| 1000 | Error | The value of the registry key could not be deleted due to an unknown reason |
| 1001 | Error | The hive of the registry key was not defined |
| 1002 | Error | The value of the registry key was not defined |
| 1003 | Error | A unknonw hive was specified |

## StartProgramTask
| Code | Status | Description |
| ---- |:------ |:-----------|
| 1| Success | The program was executed sucessfully |
| 1000 | Error | The program could not be executed due to an unknown reason |
| 1001 | Error | An unknown error occurred during the asynchronous execution of the program |

## WriteLogTask
| Code | Status | Description |
| ---- |:------ |:-----------|
| 1| Success | The log entry was written|
| 1000 | Error | The log entry could not be written due to an unknown reason |
| 1001 | Error | The directory structure of the logfile could not be created |
| 1002 | Error | The logfile could not be opened or created |