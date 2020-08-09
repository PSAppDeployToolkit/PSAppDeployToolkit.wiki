<!-- order:18 -->
# Convert-RegistryPath

## SYNOPSIS

Converts the specified registry key path to a format that is compatible with built-in PowerShell cmdlets.

## SYNAX

Convert-RegistryPath \[-Key\] \<String\> \[\[-SID\] \<String\>\] \[\<CommonParameters\>\]

## DESCRIPTION

Converts the specified registry key path to a format that is compatible with built-in PowerShell cmdlets.

Converts registry key hives to their full paths. Example: HKLM is converted to "Registry::HKEY\_LOCAL\_MACHINE".

## PARAMETERS

\-Key \<String\>

Path to the registry key to convert (can be a registry hive or fully qualified path)

\-SID \<String\>

The security identifier (SID) for a user. Specifying this parameter will convert a HKEY\_CURRENT\_USER registry key to the HKEY\_USERS\\$SID format.

Specify this parameter from the Invoke-HKCURegistrySettingsForAllUsers function to read/edit HKCU registry settings for all users on the system.

\<CommonParameters\>

This cmdlet supports the common parameters: Verbose, Debug,

ErrorAction, ErrorVariable, WarningAction, WarningVariable,

Ou\`tBuffer, PipelineVariable, and OutVariable. For more information, see

[about_CommonParameters](https:/go.microsoft.com/fwlink/?LinkID=113216).

\-------------------------- EXAMPLE 1 --------------------------

PS C:\\\>Convert-RegistryPath -Key 'HKEY\_LOCAL\_MACHINE\\SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall\\{1AD147D0-BE0E-3D6C-AC11-64F6DC4163F1}'

\-------------------------- EXAMPLE 2 --------------------------

PS C:\\\>Convert-RegistryPath -Key 'HKLM:SOFTWARE\\Microsoft\\Windows\\CurrentVersion\\Uninstall\\{1AD147D0-BE0E-3D6C-AC11-64F6DC4163F1}'

## REMARKS

To see the examples, type: "get-help Convert-RegistryPath -examples".

For more information, type: "get-help Convert-RegistryPath -detailed".

For technical information, type: "get-help Convert-RegistryPath -full".

For online help, type: "get-help Convert-RegistryPath -online"
