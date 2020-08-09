<!-- order:36 -->
# Get-ServiceStartMode

## SYNOPSIS

Get the service startup mode.

## SYNAX

Get-ServiceStartMode \[-Name\] \<String\> \[\[-ComputerName\] \<String\>\] \[\[-ContinueOnError\] \<Boolean\>\] \[\<CommonParameters\>\]

## DESCRIPTION

Get the service startup mode.

## PARAMETERS

\-Name \<String\>

Specify the name of the service.

\-ComputerName \<String\>

Specify the name of the computer. Default is: the local computer.

\-ContinueOnError \<Boolean\>

Continue if an error is encountered. Default is: $true.

\<CommonParameters\>

This cmdlet supports the common parameters: Verbose, Debug,

ErrorAction, ErrorVariable, WarningAction, WarningVariable,

OutBuffer, PipelineVariable, and OutVariable. For more information, see

[about_CommonParameters](https:/go.microsoft.com/fwlink/?LinkID=113216).

\-------------------------- EXAMPLE 1 --------------------------

PS C:\\\>Get-ServiceStartMode -Name 'wuauserv'

## REMARKS

To see the examples, type: "get-help Get-ServiceStartMode -examples".

For more information, type: "get-help Get-ServiceStartMode -detailed".

For technical information, type: "get-help Get-ServiceStartMode -full".

For online help, type: "get-help Get-ServiceStartMode -online"
