# Preamble

It was a nice Sunday in July 2017 when I suddenly noticed that <code>&lt;Insert your favorite Foe Application&gt;</code> changed something after the last update. The <code>&lt;FoeApp&gt;</code> hooked itself into the Windows auto-start and the option to disable this seemed to be broken. The only way to prevent the auto-start of <code>&lt;FoeApp&gt;</code> was to use one of the obvious Windows optimization utilities or to delete an entry in the Windows registry under <i>HKCU\Software\Microsoft\Windows\CurrentVersion\Run</i>. However, <code>&lt;FoeApp&gt;</code> did not care! After starting the app, the registry entry was there again! After fiddling around, I decided to write a small utility to delete this registry entry on each logoff. Moreover, while developing, I added further features to my utility, because there are enough <code>&lt;FoeApps&gt;</code> out there with various misbehaviors.

# How to use

TaskRunner is meant to be added as a task in the Windows task scheduler. The advantage of using this utility instead of the task scheduler directly is that the configuration of TaskRunner can be done simply by altering the XML code of the configuration. Furthermore, the configuration can contain an arbitrary number of Sub-Tasks.

The TaskRunner has only to be registered once in the task scheduler with the proper arguments. E.g.:
<code>TaskRuner.exe --run C:/tasks/config.xml --log C:/tasks/logfile.log</code>

All Sub-Tasks are now defined in the file <i>C:/tasks/config.xml</i>. Furthermore, the result of each task execution will be logged into <i>C:/tasks/logfile.log</i>. The task in the Windows Task Scheduler does not have to be altered anymore.

The utility can be used of course as a standalone application, e.g., in combination with a BAT file to run repeating tasks just by double-clicking on the BAT file.