One of the advantages of TaskRunner is that you don't have to use the Windows Task Scheduler or the Local Group Policy Editor anymore after you have defined a task of TaskRunner once at the mentioned tools.

However, this is also a possible threat. If you have placed the configuration files in a unrestricted folder of the system, everyone can alter the configuration without elevated rights. The configuration could be changed to damage the system or to delete important files.

## Recommendations

* Only use TaskRunner on trusted systems
* Keep your configurations in a restricted folder and execute TaskRunner with the privileges to access this folder
* Keep the TaskRunner application in a restricted folder to prevent execution by unprivileged users
* Restrict untrusted users from executing TaskRunner if they have elevated rights (due to some reasons)