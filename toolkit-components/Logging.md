The toolkit generates extensive logging for all toolkit and MSI operations.

The default log directory for the toolkit and MSI log files can be specified in the XML configuration file. The default directory is \<C:\\Windows\\Logs\\Software\>.

The toolkit log file is named after the application with \_PSAppDeployToolkit appended to the end, e.g.

Oracle\_JavaRuntime\_1.7.0.17\_EN\_01**\_PSAppDeployToolkit.log**

All MSI actions are logged and the log file is named according to the MSI file used on the command line, with the action appended to the log file name. For uninstallations, the MSI product code is resolved to the MSI application name and version to keep the same log file format, e.g.

Oracle\_JavaRuntimeEnvironmentx86\_1.7.0.17\_EN\_01**\_Install.log**

Oracle\_JavaRuntimeEnvironmentx86\_1.7.0.17\_EN\_01**\_Repair.log**

Oracle\_JavaRuntimeEnvironmentx86\_1.7.0.17\_EN\_01**\_Patch.log**

Oracle\_JavaRuntimeEnvironmentx86\_1.7.0.17\_EN\_01**\_Uninstall.log**
