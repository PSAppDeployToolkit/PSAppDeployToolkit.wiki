<!-- order:27 -->
# Get-FileVersion

## SYNOPSIS

Gets the version of the specified file

## SYNAX

Get-FileVersion \[-File\] \<String\> \[\[-ContinueOnError\] \<Boolean\>\] \[\<CommonParameters\>\]

## DESCRIPTION

Gets the version of the specified file

## PARAMETERS

\-File \<String\>

Path of the file

\-ContinueOnError \<Boolean\>

Continue if an error is encountered. Default is: $true.

\<CommonParameters\>

This cmdlet supports the common parameters: Verbose, Debug,

ErrorAction, ErrorVariable, WarningAction, WarningVariable,

OutBuffer, PipelineVariable, and OutVariable. For more information, see

[about_CommonParameters](https:/go.microsoft.com/fwlink/?LinkID=113216).

\-------------------------- EXAMPLE 1 --------------------------

PS C:\\\>Get-FileVersion -File "$envProgramFilesX86\\Adobe\\Reader 11.0\\Reader\\AcroRd32.exe"

## REMARKS

To see the examples, type: "get-help Get-FileVersion -examples".

For more information, type: "get-help Get-FileVersion -detailed".

For technical information, type: "get-help Get-FileVersion -full".

For online help, type: "get-help Get-FileVersion -online"
