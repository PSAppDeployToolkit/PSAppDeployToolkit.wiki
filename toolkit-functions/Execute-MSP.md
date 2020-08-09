<!-- order:23 -->
# Execute-MSP

## SYNOPSIS

Reads SummaryInfo targeted product codes in MSP file and determines if the MSP file applies to any installed products

If a valid installed product is found, triggers the Execute-MSI function to patch the installation.

## SYNAX

Execute-MSP \[-Path\] \<String\> \[\<CommonParameters\>\]

## DESCRIPTION

## PARAMETERS

\-Path \<String\>

\<CommonParameters\>

This cmdlet supports the common parameters: Verbose, Debug,

ErrorAction, ErrorVariable, WarningAction, WarningVariable,

OutBuffer, PipelineVariable, and OutVariable. For more information, see

[about_CommonParameters](https:/go.microsoft.com/fwlink/?LinkID=113216).

\-------------------------- EXAMPLE 1 --------------------------

PS C:\\\>Execute-MSP -Path 'Adobe\_Reader\_11.0.3\_EN.msp'

## REMARKS

To see the examples, type: "get-help Execute-MSP -examples".

For more information, type: "get-help Execute-MSP -detailed".

For technical information, type: "get-help Execute-MSP -full".

For online help, type: "get-help Execute-MSP -online"
